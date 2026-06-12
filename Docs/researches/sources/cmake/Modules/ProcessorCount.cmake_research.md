# Research: sources/cmake/Modules/ProcessorCount.cmake

## Purpose
- Implements the `ProcessorCount(<var>)` helper that approximates logical CPU availability by probing platform-specific system tools and environment variables.

## Important APIs/Data Structures
- Defined macros/functions: `function(ProcessorCount)`.
- Important variables touched: `CTEST_BUILD_FLAGS`, `ctest_test_args`, `count`, `cpuinfo_file`, `${var}`.
- External tools or commands referenced: `${ProcessorCount_cmd_sysctl}`, `${ProcessorCount_cmd_nproc}`, `${ProcessorCount_cmd_getconf}`, `${ProcessorCount_cmd_machinfo}`, `${ProcessorCount_cmd_mpsched}`, `${ProcessorCount_cmd_lsconf}`, `${ProcessorCount_cmd_pidin}`, `${ProcessorCount_cmd_psrinfo}`, ....

## Control Flow
- `ProcessorCount` starts with `count=0`, then walks a fallback chain of platform probes: Windows environment variable, `sysctl`, `nproc`, `getconf`, `machinfo`/`mpsched`, `lsconf`, `pidin`, and other host-specific utilities. The first successful positive result wins; otherwise the function returns `0`.

## Dependencies
- Listed-module dependencies: `sources/cmake/Modules/ProcessorCount.cmake`.
- Program probes: `ProcessorCount_cmd_sysctl`, `ProcessorCount_cmd_nproc`, `ProcessorCount_cmd_getconf`, `ProcessorCount_cmd_machinfo`, `ProcessorCount_cmd_mpsched`, `ProcessorCount_cmd_lsconf`, `ProcessorCount_cmd_pidin`, `ProcessorCount_cmd_psrinfo`, `ProcessorCount_cmd_uname`, `ProcessorCount_cmd_sysinfo`.
- Runtime command dependencies inferred from the file: `${ProcessorCount_cmd_sysctl}`, `${ProcessorCount_cmd_nproc}`, `${ProcessorCount_cmd_getconf}`, `${ProcessorCount_cmd_machinfo}`, `${ProcessorCount_cmd_mpsched}`, `${ProcessorCount_cmd_lsconf}`, `${ProcessorCount_cmd_pidin}`, `${ProcessorCount_cmd_psrinfo}`, `${ProcessorCount_cmd_uname}`, `${ProcessorCount_cmd_sysinfo}`.

## Integration Points
- Typical integration points are dashboard scripts, superbuilds, and test orchestration that need a heuristic parallelism level for `ctest` or custom build flags.
- Notable state handoff variables: `WIN32`, `CMAKE_MATCH_1`, `CMAKE_MATCH_`.

## Risks
- The result is heuristic rather than authoritative: command availability, localized command output, containers, cpuset limits, and vendor-specific formatting can all yield `0` or an inaccurate count. Callers should treat the output as a tuning hint, not a hard scheduling contract.

## Test/Build Signals
- Positive build/test signal is a nonzero integer written to the caller’s variable and then used successfully for parallel build or test flags. A return value of `0` is the built-in failure signal and should trigger conservative caller behavior.
