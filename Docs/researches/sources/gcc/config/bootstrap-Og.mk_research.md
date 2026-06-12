# Research: sources/gcc/config/bootstrap-Og.mk

## Purpose
`bootstrap-Og.mk` selects `-Og` for bootstrap compilation, favoring debuggability over aggressive optimization.

## Important APIs/data structures
It sets `BOOT_CFLAGS := -Og $(filter-out -O%, $(BOOT_CFLAGS))`.

## Control flow
Like the other optimization fragments, it immediately filters prior optimization flags out of `BOOT_CFLAGS` and injects `-Og`.

## Dependencies
It depends on GNU make and on GCC bootstrap makefiles using `BOOT_CFLAGS`.

## Integration points
The file is included by `BUILD_CONFIG` selections for debug-oriented bootstrap runs.

## Risks
`-Og` can change bootstrap timing and codegen characteristics relative to normal release-like builds, so compare results may differ from default performance expectations.

## Test/build signals
Compile commands for bootstrap stages should show `-Og` in place of other `-O` levels.
