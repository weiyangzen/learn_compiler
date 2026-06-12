# Research: sources/gcc/contrib/reghunt/bin/gcc-build-simple

## Purpose
Builds only enough of GCC to obtain a target frontend executable such as `cc1`, `cc1plus`, or `f951` for regression hunting.

## Important APIs/Data Structures
Consumes `REG_OBJDIR`, `REG_GCCSRC`, `REG_PREFIX`, `REG_LANGS`, `REG_CONFOPTS`, `REG_COMPILER`, `REG_BLD`, and `REG_MAKE_J`. It writes fine-grained make logs under `${REG_BUILDDIR}/logs/${BUGID}/${ID}` and stores transient build products in `REG_OBJDIR`.

## Control Flow
After recreating the object directory, it runs `configure`, opportunistically builds prerequisite libraries and `configure-gcc`, applies compatibility hacks for older branch layouts, enters `gcc/`, and builds only the requested compiler executable.

## Dependencies
Requires GCC sources, `make`, and a host that can configure the targeted revision. The script assumes historical GCC directory layouts and uses ad hoc symlink/hack logic for older branches.

## Integration Points
This is the fast-path build step for `reghunt` when a full install is unnecessary. The predicate test scripts later execute the built compiler via environment variables.

## Risks
The branch-specific hacks make behavior revision-sensitive and brittle. Partial builds can mask issues that would surface only in a full bootstrap, so it is suitable only for narrowly scoped frontend/regression tests.

## Test/Build Signals
Per-stage logs document which prerequisite build steps succeeded or were tolerated via `|| true`. The final compiler-specific make log and exit code are the decisive signals.
