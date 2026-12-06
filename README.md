# Git Sync for Orca

VS Code's status bar sync indicator, for [Orca](https://orca.dev). The status bar shows the
focused workspace's branch, how many commits there are to pull and to push, and how many files
are uncommitted:

```text
main  ↓2 ↑1  ●3
```

| Mark | Meaning                                                       |
| ---- | ------------------------------------------------------------- |
| `↓`  | commits on the upstream you have not pulled yet               |
| `↑`  | local commits not pushed yet                                  |
| `●`  | uncommitted files (staged, unstaged and untracked)            |

The item is yellow when there is something to pull, the accent color when there is only something
to push, and green when the branch is in sync. Hovering shows the upstream and when it was last
fetched. Pressing it opens Source Control, where Orca's own pull, push and sync buttons are.

## How it works

- Every 5 seconds it reads the focused workspace with `git rev-list --left-right --count` and
  `git status --porcelain`, and right away when the focus moves to another workspace.
- Every 3 minutes, like VS Code's autofetch, it runs `git fetch --quiet --no-tags --prune` so the
  pull count follows the remote. A fetch that needs a password fails quietly
  (`GIT_TERMINAL_PROMPT=0`) instead of hanging.
- Workspaces on an SSH or runtime host are skipped: `git` runs on the desktop machine.

## Access

It is a `trusted-worker` plugin: its code runs in a Node.js process with your user's access, and
it asks Orca for one capability, `workspace:read` (the workspaces' paths and branches). Read
[`main.ts`](main.ts) before you approve it; it is about a hundred lines.

## Install

```sh
orca plugin install v1cferr/orca-git-sync
```

Orca prints what it would grant and the command to re-run with `--approve`.

## License

[MIT](LICENSE)
