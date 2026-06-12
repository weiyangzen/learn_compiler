# Research: sources/automake/maintainer/am-xft

## Purpose
`am-xft` is a thin maintainer convenience wrapper that cleans the tree, bootstraps, builds a distribution tarball, and then hands control to `am-ft` for remote testing.

## Important APIs/Data Structures
- It uses two overridable environment variables, `MAKE` and `GIT`, defaulting to `make` and `git`.
- The script is a single command pipeline: `git clean -fdx && make bootstrap && make dist && exec am-ft "$@"`.

## Control Flow
- It first removes untracked and ignored files with `git clean -fdx`.
- If that succeeds, it runs the bootstrap step, then `make dist`.
- On success it replaces itself with `am-ft`, forwarding all original arguments to the remote-test workflow.

## Dependencies
- Requires `git`, `make`, and `am-ft` to be available.
- Assumes the caller wants a fully clean working tree and a fresh distribution tarball.
- Depends on whatever local bootstrap and dist targets are defined for Automake.

## Integration Points
- This is an orchestration shim over repository maintenance and the `am-ft` remote-test helper.
- It belongs to the maintainer toolchain, not the downstream Automake runtime/install path.
- By using `exec am-ft`, it intentionally makes `am-ft` the long-lived process once preparation is complete.

## Risks
- `git clean -fdx` is destructive to untracked files, so misuse can delete local work products.
- Any failure in bootstrap or dist stops the chain before remote testing begins.
- The script assumes a repository layout and build system where those targets are valid and safe.

## Test/Build Signals
- Local build signals are successful `bootstrap` and `dist` runs.
- Remote signals are inherited from `am-ft` after `exec`.
- Because the script is tiny, the main verification is whether the orchestration sequence works end-to-end on a clean tree.
