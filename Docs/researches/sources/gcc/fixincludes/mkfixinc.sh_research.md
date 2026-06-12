# Research: sources/gcc/fixincludes/mkfixinc.sh

## Purpose
`mkfixinc.sh` is a build helper that chooses whether a target platform needs active include fixing at all. It emits the `fixinc.sh` launcher script, either as a no-op for excluded targets or from a template for normal targets.

## Important APIs/Data Structures
- Input: one required target-machine triplet argument.
- Local variables:
  `machine`
  `target=fixinc.sh`
- Target filter list encoded as a shell `case` statement.

## Control Flow
1. Validate that exactly one target triplet argument was provided.
2. Match the triplet against a list of platforms where include fixing should be disabled.
3. For disabled targets, generate a trivial `fixinc.sh` script that exits `0`.
4. Otherwise, copy `${srcdir}/fixinc.in` to `fixinc.sh`.
5. Mark the result executable.

## Dependencies
- Requires `/bin/sh`, `cat`, `chmod`, and the `srcdir` environment variable for normal generation.
- Depends on the build-system understanding of which platforms should bypass `fixincludes`.

## Integration Points
- Used by the GCC build process when configuring the fixincludes stage.
- Determines whether runtime pieces such as `fixincl` and the environment variables in `fixlib.h` will be exercised for a given target.
- Changes here alter whether the entire `tests/base/...` style machinery is relevant for a platform.

## Risks
- The exclusion list is policy-heavy; stale triplet matching can either skip needed fixes or run unnecessary ones.
- The no-op path is intentionally silent, so mistaken exclusions may only surface as later compile failures against system headers.
- Relies on `${srcdir}/fixinc.in` being available in non-no-op builds.

## Test/Build Signals
- Build signal is the presence of an executable `fixinc.sh`.
- Misconfiguration shows up as a usage error or as later build/test failures on targets whose headers remain unfixed.
- Target-specific disablement for MinGW, musl, VxWorks 7, and some PowerPC embedded triplets is the main observable policy output.
