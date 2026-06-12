# Research: sources/gcc/gcc/config/aarch64/gcc-auto-profile

## Purpose
Runs Linux `perf` in a way that is suitable for GCC AutoFDO/auto-profile data collection on AArch64, preferring branch records when possible and falling back to Arm SPE or plain sampling.

## Important APIs/Data Structures
Important shell variables are `use_brbe`, `output`, and `FLAGS`. External interfaces are `perf record`, `perf list`, `/proc/cpuinfo`, and the user-supplied workload command.

## Control Flow
The script probes branch-stack support by running `perf record -j any,u /bin/true` and scanning stderr, optionally adjusts user/kernel collection via `--kernel` or `--all`, then chooses one of three paths: BRBE branch sampling, SPE branch profiling, or plain perf recording with warning messages.

## Dependencies
Depends on Linux `perf`, a readable `/proc/cpuinfo`, and AArch64-specific events such as `arm_spe_0/branch_filter=1/` when BRBE is unavailable.

## Integration Points
This script is a tooling helper around GCC auto-profile workflows rather than part of code generation. It prepares `perf.data` in the format later processing expects for profile-guided optimization.

## Risks
The BRBE probe is error-string based, so perf output changes could break detection. Virtualized environments are explicitly called out as potentially unreliable, and fallback collection may gather weaker data than intended.

## Test/Build Signals
Practical signals are successful creation of `perf.data`, correct branch/SPE event selection, and warning paths on unsupported systems. This is environment-sensitive, so validation is closer to integration testing than unit testing.
