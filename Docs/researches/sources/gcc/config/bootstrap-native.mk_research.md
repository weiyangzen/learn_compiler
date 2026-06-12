# Research: sources/gcc/config/bootstrap-native.mk

## Purpose
`bootstrap-native.mk` tunes bootstrap compilation for the local machine by adding native architecture and tuning flags.

## Important APIs/data structures
The file sets `BOOT_CFLAGS := -march=native -mtune=native $(BOOT_CFLAGS)`.

## Control flow
On inclusion it prepends native code-generation flags to bootstrap C flags without filtering prior settings.

## Dependencies
It depends on the compiler understanding `-march=native` and `-mtune=native`.

## Integration points
This fragment is selected through `BUILD_CONFIG` for host-specific performance experiments or local builds.

## Risks
It reduces portability of produced bootstrap binaries and may hit unsupported or unstable native-feature detection on unusual hosts.

## Test/build signals
Compile commands should show `-march=native -mtune=native`, and the bootstrap should only be expected to run on compatible local hardware.
