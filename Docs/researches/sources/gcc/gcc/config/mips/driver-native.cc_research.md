# Research: sources/gcc/gcc/config/mips/driver-native.cc

## Purpose
This file implements the MIPS driver's `%:local_cpu_detect(...)` spec function used to expand `-march=native` and `-mtune=native` based on the host CPU.

## Important APIs/Data Structures
- `host_detect_local_cpu(int argc, const char **argv)` is the sole entry point.
- It scans `/proc/cpuinfo`, optionally reads `AT_BASE_PLATFORM` via `getauxval`, and falls back to `_MIPS_ARCH` when available.
- It builds the replacement spec fragment with `reconcat`, optionally prepending `-mnan=2008` when `__mips_nan2008` is defined.

## Control Flow
The function validates the requested mode (`arch` or `tune`), tries `/proc/cpuinfo` pattern matching first, then falls back to auxiliary-vector and compile-time architecture hints. If a CPU is detected, it returns a synthesized `-march=` or `-mtune=` fragment; otherwise the original native option effectively disappears.

## Dependencies
- Depends on GCC driver support headers and host facilities such as `/proc/cpuinfo`, `getauxval`, and `_MIPS_ARCH`.
- Uses GCC string helpers like `startswith` and `reconcat`.

## Integration Points
- Invoked from driver spec expansion through `%:local_cpu_detect(arch)` or `%:local_cpu_detect(tune)`.
- Consumed by `gnu-user.h` when native MIPS detection is enabled on a MIPS host.

## Risks
- Detection is string-pattern based and limited to the CPU names hardcoded here.
- If `/proc/cpuinfo` formats change or host environments omit the expected data, native detection silently falls back or disappears.
- The emitted spec fragment is hand-built text; malformed concatenation would affect driver option parsing.

## Test/Build Signals
Signals include driver spec tests for `-march=native` and `-mtune=native` on MIPS hosts, plus correct fallback behavior when detection sources are missing.
