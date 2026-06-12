# Research: sources/gcc/gcc/config/arm/driver-arm.cc

## Purpose
This file implements ARM driver-side native CPU detection for `-march=native`, `-mcpu=native`, and `-mtune=native`. It runs in the GCC driver, not in the code generator.

## Important APIs/data structures
- `struct vendor_cpu { const char *part_no; const char *arch_name; const char *cpu_name; }`
- `struct vendor { const char *vendor_no; const struct vendor_cpu *vendor_parts; }`
- `host_detect_local_cpu(int argc, const char **argv)`, the single exported function in this file.
- Included data dependency: `arm-native.h`, which provides `vendors_table`.

## Control flow
- Validates that at least one argument exists and that it is one of `arch`, `cpu`, or `tune`.
- Reads CPU identification data from `GCC_CPUINFO` if set, otherwise `/proc/cpuinfo`.
- Scans for `CPU implementer` to choose a vendor table, then `CPU part` to choose a matching CPU entry.
- Returns a synthesized option like `-march=<arch>` or `-mcpu=<cpu>` using `concat`.
- If detection fails, falls back to configured defaults from `configure_default_options`, first for the requested option and then for `arch`.

## Dependencies
- Driver and config headers: `config.h`, `system.h`, `coretypes.h`, `tm.h`, `configargs.h`.
- Runtime environment dependency on `/proc/cpuinfo` formatting or an alternate `GCC_CPUINFO` file.
- Generated/static data from `arm-native.h`.

## Integration points
- Invoked by the GCC spec parser via `%:local_cpu_detect(args)` from `gcc.cc`.
- Converts host CPU identification into explicit target flags that the rest of the driver and backend understand.
- Shares a data contract with `parsecpu.awk`, which can generate native-driver tables in other parts of the ARM configuration flow.

## Risks
- Parsing `/proc/cpuinfo` is format-sensitive and Linux-specific.
- The argument validation uses string comparisons directly; unsupported spellings are silently routed to fallback behavior.
- Unknown vendors or parts drop back to configured defaults, which is safe but can hide stale detection tables.

## Test/build signals
- Native option tests for `-march=native`, `-mcpu=native`, and `-mtune=native` are the main behavioral checks.
- Mocking `GCC_CPUINFO` provides a deterministic way to test vendor/part mapping.
- Driver-level regression tests should verify fallback to configured defaults when detection fails.
