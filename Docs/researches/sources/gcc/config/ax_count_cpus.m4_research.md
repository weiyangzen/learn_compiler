# Research: sources/gcc/config/ax_count_cpus.m4

## Purpose
`ax_count_cpus.m4` detects how many logical CPUs are available and exposes that value as `CPU_COUNT` for configure-time decisions.

## Important APIs/data structures
The single macro is `AX_COUNT_CPUS`. Important variables are `CPU_COUNT`, `host_os`, and the caller-provided success or failure action blocks.

## Control flow
The macro requires canonical host data and `egrep`, then tries increasingly weaker probes. It starts with generic commands such as `getconf` and `nproc`, then uses host-specific preferred mechanisms like `lscpu`, `sysctl`, `psrinfo`, or Windows registry views, then tries less-preferred generic `sysctl`, and finally falls back to slower platform-specific heuristics such as parsing `/proc/cpuinfo` or `dmesg`. If a positive count is found it reports the value and runs the success action; otherwise it either runs the caller's failure action or defaults to `CPU_COUNT=1`.

## Dependencies
The macro depends on Autoconf, canonical host names, and a wide range of optional host tools including `getconf`, `nproc`, `lscpu`, `sysctl`, `psrinfo`, `cpuctl`, `reg`, and `grep`.

## Integration points
Build systems can use `CPU_COUNT` to size parallel test or build jobs, choose bootstrap defaults, or tune generated scripts.

## Risks
Because it favors availability over uniformity, different hosts can yield counts via different semantics. Some methods report logical CPUs, some can be stale in containers, and some parse localized or unstable command output.

## Test/build signals
Signals include the configure log line `checking the number of available CPUs`, a nonzero `CPU_COUNT`, and correct caller behavior when the macro cannot detect a value.
