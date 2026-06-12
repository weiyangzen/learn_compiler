# Research: sources/gcc/gcc/config/i386/darwin64-biarch.h

## Purpose
Configures a Darwin x86_64 host/compiler to default to 64-bit output while preserving an `i386` multilib through `-m32`.

## Important APIs/Data Structures
- `DARWIN_ARCH_SPEC "%{m32:i386;:x86_64}"`
- `TARGET_64BIT_DEFAULT`
- `TARGET_BI_ARCH`
- `SUBTARGET_EXTRA_SPECS`

## Control Flow
Like the 32-bit companion header, this file only overrides macros that later driver/backend code expands.

## Dependencies
Depends on `darwin.h` conventions and the shared Darwin extra spec definitions.

## Integration Points
It is the minimal overlay that changes the Darwin driver's default architecture choice and bitness policy for bi-arch toolchains.

## Risks
Because it is small and declarative, regressions usually come from inclusion order or mismatched assumptions with Darwin multilib packaging.

## Test/Build Signals
Driver tests should confirm default `x86_64` mode and correct `-m32` fallback to `i386`.
