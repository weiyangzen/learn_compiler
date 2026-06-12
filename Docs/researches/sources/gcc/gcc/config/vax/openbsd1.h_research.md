# Research: sources/gcc/gcc/config/vax/openbsd1.h

## Purpose
This minimal header sets legacy OpenBSD/VAX configuration flags before inclusion of shared OpenBSD target support.

## Important APIs/data structures
- `OBSD_OLD_GAS`
- `OBSD_NO_DYNAMIC_LIBRARIES`

## Control flow
- There is no executable logic; the file acts as a pre-include feature switch.
- `OBSD_OLD_GAS` signals that the configuration should target an older assembler interface.
- `OBSD_NO_DYNAMIC_LIBRARIES` forces downstream OpenBSD support code to avoid dynamic-library assumptions.

## Dependencies
- Intended to be included before a common OpenBSD target header that interprets these macros.
- Depends entirely on downstream consumers recognizing the two feature flags.

## Integration points
- Influences later header logic rather than backend implementation directly.
- Shapes assembler and linking capabilities inherited by the final OpenBSD1/VAX configuration.

## Risks
- Because the file is just two flags, its meaning is easy to miss while still having broad configuration impact.
- Removing or renaming either macro can silently select incompatible OpenBSD support paths.

## Test/build signals
- Validation is mostly indirect: successful configuration and correct driver behavior for legacy OpenBSD/VAX targets.
- Any consumer mismatch will usually surface as incorrect assembler/linker options rather than local compilation errors.
