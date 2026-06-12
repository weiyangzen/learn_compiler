# Research: sources/gcc/gcc/config/pa/pa32-openbsd.h

## Purpose
This header is the minimal PA32 OpenBSD overlay. Its job is to force the PA target into 32-bit ELF mode and otherwise inherit behavior from the common PA configuration.

## Important APIs/Data Structures
- Single substantive override: `TARGET_ELF32 = 1`.

## Control Flow
- The control effect is entirely compile-time: generic PA defaults treat the target as non-ELF unless overridden, so this file selects the ELF32 ABI branch for all downstream logic inherited from `pa.h`.

## Dependencies
- Depends on `pa.h` and the OpenBSD target assembly/link specs defined outside this file.

## Integration Points
- Serves as an ABI selection layer for OpenBSD PA-RISC configurations.
- Indirectly affects sectioning, calling convention, and object-format decisions because many `pa.h` macros branch on `TARGET_ELF32`.

## Risks
- Small file, but missing this override would send the target down the wrong object-format path.
- Because all behavior is inherited, incorrect include ordering would be enough to invalidate the intended ABI.

## Test/Build Signals
- OpenBSD PA configuration should show ELF32 object generation.
- Bootstrap or link failures involving object-format mismatches would be the clearest signal of breakage.
