# Research: sources/gcc/contrib/git-descr.sh

## Purpose
`git-descr.sh` converts a git commit into GCC’s monotonic revision-style identifier, such as `rNNNN-<distance>-g<hash>`, using `basepoints/gcc-*` tags and upstream branch ancestry checks.

## Important APIs/data structures
Key shell state is `short`, `long`, `c`, and derived variables `r`, `o`, `rr`, and `m`. It uses `git describe`, `git rev-parse`, `git merge-base`, and `gcc-config.upstream` to locate the relevant basepoint and verify that the described commit belongs on either `origin/master` or a release branch.

## Control flow
The script parses `--short`, `--long|--full`, or an explicit commit argument. It runs `git describe` with a `basepoints/gcc-[0-9]*` match, rewrites the result into GCC revision syntax, fills in zero-distance cases by appending a full or abbreviated hash, then checks whether the commit is an ancestor of the chosen upstream branch. Only if that ancestry test passes does it print the description.

## Dependencies
Depends on git tags named `basepoints/gcc-*`, git config `gcc-config.upstream`, and the existence of `releases/gcc-<rev>` branches for release lines.

## Integration points
Exposed as the `gcc-descr` alias and partially open-coded inside `gcc_update` to write revision metadata.

## Risks
If the repository lacks basepoint tags or the configured upstream, output is empty. The ancestry gate deliberately suppresses descriptions for commits outside recognized GCC branch lines, which can surprise users on topic branches or shallow clones.

## Test/build signals
Success is a printed revision identifier. Absence of output is effectively a failure or “not describable” signal.
