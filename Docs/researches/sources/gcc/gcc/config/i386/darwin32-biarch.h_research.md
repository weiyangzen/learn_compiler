# Research: sources/gcc/gcc/config/i386/darwin32-biarch.h

## Purpose
Adjusts the Darwin x86 target so a 32-bit host/compiler defaults to `i386` while still supporting an `x86_64` multilib.

## Important APIs/Data Structures
- `DARWIN_ARCH_SPEC "%{m64:x86_64;:i386}"`
- `TARGET_64BIT_DEFAULT 0`
- `TARGET_BI_ARCH`
- `SUBTARGET_EXTRA_SPECS`

## Control Flow
The header overrides a few macros from `darwin.h`; GCC later consumes those macros while building driver command lines and target defaults.

## Dependencies
Depends on Darwin target infrastructure and the `DARWIN_EXTRA_SPECS` bundle defined elsewhere.

## Integration Points
This file is the small bi-arch overlay that determines which Darwin architecture string and default bitness the driver will choose.

## Risks
Its effect is entirely inclusion-order-dependent. A bad `DARWIN_ARCH_SPEC` would make the driver invoke the wrong assembler/linker architecture mode.

## Test/Build Signals
Driver tests should verify default `-arch i386` behavior and correct `-m64` switching to `x86_64`.
