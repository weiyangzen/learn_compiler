# Research: sources/gcc/config/bootstrap-O1.mk

## Purpose
`bootstrap-O1.mk` is a build-configuration fragment that forces bootstrap compiler builds to use `-O1`.

## Important APIs/data structures
The only meaningful setting is `BOOT_CFLAGS := -O1 $(filter-out -O%, $(BOOT_CFLAGS))`, which rewrites the bootstrap C flags.

## Control flow
When this make fragment is included, GNU make immediately removes any existing optimization options from `BOOT_CFLAGS` and prepends `-O1`. There is no branching or deferred logic.

## Dependencies
It depends on GNU make functions, especially `filter-out`, and on the surrounding bootstrap makefiles honoring `BOOT_CFLAGS`.

## Integration points
The file is selected through GCC `BUILD_CONFIG` mechanisms and influences stage1 bootstrap compilation flags.

## Risks
The fragment is minimal, so the main risk is interacting unexpectedly with other included bootstrap fragments that also rewrite `BOOT_CFLAGS`.

## Test/build signals
Signals are visible in emitted bootstrap compile commands showing `-O1` instead of the default optimization level.
