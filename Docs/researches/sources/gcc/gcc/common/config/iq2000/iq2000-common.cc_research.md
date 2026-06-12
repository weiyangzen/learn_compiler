# Research: sources/gcc/gcc/common/config/iq2000/iq2000-common.cc

## Purpose
This file is the Vitesse IQ2000 backend's bare common-hook instantiation.

## Important APIs/Data Structures
The only important exported object is `targetm_common`, built entirely from shared defaults.

## Control Flow
There is no local runtime logic.

## Dependencies
It depends on the common target-hook machinery and whatever default behaviors `TARGETM_COMMON_INITIALIZER` supplies.

## Integration Points
IQ2000 inherits all common-target defaults through this file.

## Risks
The only real risk is omission: if IQ2000 needs any target-specific common hook behavior, this file will not provide it.

## Test/Build Signals
The signal is successful compilation and linkage of the IQ2000 backend with default common hooks.
