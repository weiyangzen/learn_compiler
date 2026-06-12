# Research: sources/gcc/contrib/check_makefile_deps.sh

## Purpose
Audits dependency accuracy in `gcc/Makefile.in` from an existing GCC build tree. It rebuilds each object’s dependency file, compares it to what `make -d` considers older prerequisites, and reports missing or unneeded dependencies.

## Important APIs/data structures
- User-tunable variables near the top: `start_after`, `skip`, `hidden_dep_files`, `MAKE`, `EGREP`.
- Working files produced per object: `depfile`, `make-d-log`, `hdrs`, `not-up-to-date`, `deps`.
- Shell loop over `*.o` objects in the current `build-tree/gcc` directory.

## Control flow
The script enforces execution from an up-to-date build-tree `gcc` directory by checking for `c-family/c-common.o`. For each object file not skipped, it temporarily renames the object aside, rebuilds dependency output with `CFLAGS='-MM -MF depfile'`, restores the object, touches targets with `make -t`, and captures verbose `make -d` output for that object.

It extracts declared headers from `depfile`, derives “older than target” and “newer than target” prerequisite sets from the make debug log, and then uses `join` to compute missing dependencies and unneeded dependencies. Missing dependencies are treated as failures; unneeded ones are reported informationally.

## Dependencies
- POSIX shell, GNU `make`, `grep -E`, `sort`, `join`, `sed`, and a GCC-capable host compiler in the existing build tree.
- An already built GCC object directory.

## Integration points
- Maintenance tool for GCC build-system correctness, especially generated dependency edges in `Makefile.in`.
- Assumes host compiler behavior compatible with the `-MM -MF` dependency-generation path.

## Risks
- It mutates object files temporarily via `.backup` renames, so interruptions can leave the tree in a partially modified state.
- Build-tree and host-compiler assumptions are strict; running in the wrong directory or non-stage1 setups can produce misleading failures.
- The hidden-dependency allowlist encodes special cases that may age poorly.

## Test/build signals
- Exit status is nonzero when missing or stale prerequisites are detected.
- Printed `missing deps for <obj>` output is the actionable signal for `Makefile.in` fixes.
- `unneeded deps` output is informative and deliberately does not fail the run.
