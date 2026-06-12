# Research: sources/gcc/contrib/git-undescr.sh

## Purpose
`git-undescr.sh` performs the inverse of `git-descr.sh`: it resolves a GCC revision-style identifier like `rNNNN-<distance>` back to a concrete git commit.

## Important APIs/data structures
It parses the incoming revision string with `sed` into `r` (the base release number) and `n` (the offset from the basepoint). It consults `gcc-config.upstream`, tries `releases/gcc-<r>` first, then falls back to `master`, and uses `git describe` on the chosen branch tip to determine the branch’s current offset from the matching basepoint.

## Control flow
The script validates the input format, resolves the branch head commit `h`, computes the current basepoint distance `p` for that branch, then prints `git rev-parse --verify $h~(p-n)`, effectively walking backward from the branch head to the requested GCC revision.

## Dependencies
Depends on the same basepoint tags and upstream branch structure as `git-descr.sh`, plus `expr`, `sed`, and git.

## Integration points
Installed as the `gcc-undescr` alias and useful for moving between GCC revision numbers and git commits in scripts or developer workflows.

## Risks
It assumes linear ancestry from the chosen branch head back through the requested revision count. If branch topology or tags do not match those assumptions, the computed ancestor can be wrong or missing.

## Test/build signals
Success is a printed commit hash from `git rev-parse --verify`. Invalid formats fail early with `Invalid id`.
