# Research: sources/gcc/gcc/config/xtensa/xtensa-opts.h

## Purpose
This small header reserves an explicit sentinel value for the Xtensa `-mstrict-alignment` option state. It lets the backend distinguish “user did not specify a value” from true/false settings.

## Important APIs/data structures
- `enum xtensa_strict_alignment_setting { XTENSA_STRICT_ALIGNMENT_UNDEFINED = -1 }`.

## Control flow
There is no runtime flow in the header. The enum constant is later checked by backend option override logic to derive a default from hardware capabilities.

## Dependencies
The header is standalone except for consumers in the Xtensa backend option machinery.

## Integration points
`xtensa_option_override()` in `xtensa.cc` uses this sentinel to initialize strict-alignment behavior from `XCHAL_UNALIGNED_*` hardware flags when the user left the option unspecified.

## Risks
The risk is low, but any code that assumes the option is boolean rather than tri-state would misuse this value. The dedicated enum reduces that chance.

## Test/build signals
Option-parsing and backend-default tests around `-mstrict-alignment` are the meaningful signal. Build-time evidence is simply that the backend still compiles with the enum-based sentinel.
