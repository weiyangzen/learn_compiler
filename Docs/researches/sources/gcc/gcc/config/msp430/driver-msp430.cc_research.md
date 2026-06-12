# Research: sources/gcc/gcc/config/msp430/driver-msp430.cc

## Purpose
Implements MSP430 GCC driver spec helper functions. These helpers derive `-mcpu` from `-mmcu`, set driver-side target variables, select the hardware multiply support library, locate `devices.csv` support data, and normalize memory-region options before link-time propagation.

## Important APIs/data structures
- `msp430_select_cpu(int, const char**)`: maps MCU metadata to `-mcpu=msp430`, `msp430x`, or `msp430xv2`.
- `msp430_set_driver_var(int, const char**)`: mutates `msp430_warn_devices_csv` and `msp430_devices_csv_loc`.
- `msp430_select_hwmult_lib(int, const char**)`: returns `-lmul_none`, `-lmul_16`, `-lmul_32`, or `-lmul_f5`.
- `msp430_get_linker_devices_include_path(...)`: turns a discovered `devices.csv` path into a `-L...` search directory.
- `msp430_propagate_region_opt(...)`: suppresses invalid propagation of `lower` region options unless the lower-region prefix option is also enabled.
- Shared MCU metadata: `extracted_mcu_data` from `msp430-devices.h`.

## Control flow
- `msp430_select_cpu` validates argument count, calls `msp430_extract_mcu_data`, then switches on `extracted_mcu_data.revision`; unknown MCUs return `NULL` and let the compiler proper warn later.
- `msp430_set_driver_var` is a small dispatcher keyed by variable name; unsupported names trigger `error`.
- `msp430_select_hwmult_lib` has three major paths: `default`, explicit `hwmult`, and MCU-derived `mcu`. Repeated options are resolved by inspecting the last argument.
- `msp430_get_linker_devices_include_path` calls `msp430_check_env_var_for_devices`; if no path is found it returns `NULL`, otherwise it strips the filename with `msp430_dirname` and prefixes `-L`.
- `msp430_propagate_region_opt` returns the original region except the special `lower` case, which becomes `none` unless the second argument is `-muse-lower-region-prefix`.

## Dependencies
- Includes GCC driver/core headers plus `msp430-devices.h`.
- Relies on `msp430_extract_mcu_data`, `msp430_check_env_var_for_devices`, and `msp430_dirname` implemented in `msp430-devices.cc`.
- Uses driver diagnostics (`error`) and GCC utility macros such as `ARRAY_SIZE`.

## Integration points
- Registered through `EXTRA_SPEC_FUNCTIONS` in `msp430.h` and invoked from driver spec strings.
- Determines multilib selection, link library choice, and linker script/include path behavior.
- Shares MCU metadata logic with the compiler proper, keeping `-mmcu` interpretation consistent across phases.

## Risks
- The file assumes repeated spec arguments should be resolved by taking the last one; mismatched spec generation could still pass surprising argument orders.
- Driver-side variable mutation only supports two names, so future spec extensions require code changes.
- MCU lookup failure is intentionally deferred in some paths, which can make the source of a bad option less obvious.

## Test/build signals
- Driver tests should verify `-mmcu` injects the expected `-mcpu`.
- Library-selection tests should cover `-mhwmult=*`, `-mmcu=*`, repeated options, and fallback to `-lmul_none`.
- Linker path tests should confirm `devices.csv` discovery adds the correct `-L` directory and region propagation rewrites invalid `lower` cases to `none`.
