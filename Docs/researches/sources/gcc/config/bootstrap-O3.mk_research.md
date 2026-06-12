# Research: sources/gcc/config/bootstrap-O3.mk

## Purpose
`bootstrap-O3.mk` forces bootstrap compiler builds to use `-O3`.

## Important APIs/data structures
Its single setting is `BOOT_CFLAGS := -O3 $(filter-out -O%, $(BOOT_CFLAGS))`.

## Control flow
Inclusion rewrites `BOOT_CFLAGS` immediately, stripping existing `-O*` options and replacing them with `-O3`.

## Dependencies
It depends on GNU make variable expansion and the surrounding bootstrap system consuming `BOOT_CFLAGS`.

## Integration points
Used through `BUILD_CONFIG` to stress optimized bootstrap behavior.

## Risks
Higher optimization may expose compiler bugs or bootstrap instability on marginal hosts compared with default settings.

## Test/build signals
The signal is straightforward: bootstrap compile lines should contain `-O3`.
