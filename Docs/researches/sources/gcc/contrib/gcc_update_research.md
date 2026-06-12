# Research: sources/gcc/contrib/gcc_update

## Purpose
`gcc_update` updates a local GCC checkout from git, Mercurial, or Subversion while preserving timestamp relationships for generated files. Its design avoids forcing end users to rerun autoconf, gperf, yacc, and similar generators after an update or local patch application.

## Important APIs/data structures
Important shell functions are `files_and_dependencies`, `touch_files`, `touch_files_reexec`, and `apply_patch`. `files_and_dependencies` is the main data table: a hardcoded mapping from generated files to their source dependencies across GCC, libraries, and top-level build files. `touch_files` synthesizes a temporary Makefile that touches stale generated outputs in dependency order.

## Control flow
The script validates that it is running in a GCC tree, parses special modes (`--patch`, `--touch`, `--list`, `--help`, `--silent`), detects the VCS by checking `.git`, `.hg`, or `.svn`, and applies default update flags unless `--nostdflags` is present. For git and hg it rejects dirty trees; hg also rejects applied mq patches. After a successful pull/update it computes revision metadata, writes `LAST_UPDATED` and `gcc/REVISION`, then re-execs itself in `--touch` mode so timestamp adjustment uses the current script body.

## Dependencies
Depends on `git`, `hg`, or `svn`, `make`, `patch`, `gzip`, `bzip2`, `sed`, `awk`, `grep`, and a POSIX shell.

## Integration points
Invoked directly by developers and indirectly by `gcc_build`. The generated `LAST_UPDATED` and `gcc/REVISION` files feed source-tree metadata, while the dependency table reflects many generated artifacts across GCC subprojects.

## Risks
The dependency list is manual and can drift as new generated files appear. `git pull --rebase` and patch application mutate the working tree. On update failures it still attempts timestamp repair via a subshell re-exec, which can mask the exact failure sequence if debugging.

## Test/build signals
Success is indicated by a completed VCS update, refreshed `LAST_UPDATED` and `gcc/REVISION`, and repeated `make -f Makefile.$$ all` passes until no more `Touching` lines appear.
