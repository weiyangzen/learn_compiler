# Research: sources/gcc/gcc/config/i386/biarchx32.h

## Purpose
Selects x32 as the default ABI for a bi-arch-capable i386/x86-64 compiler configuration.

## Important APIs/Data Structures
- `TARGET_64BIT_DEFAULT`
- `TARGET_BI_ARCH`
- Option masks `OPTION_MASK_ISA_64BIT` and `OPTION_MASK_ABI_X32`

## Control Flow
Like `biarch64.h`, this file is pure macro configuration and is intended to be included before OS-specific overrides.

## Dependencies
Depends on the option-mask definitions and the target machinery that interprets x32 ABI mode.

## Integration Points
It influences default ABI selection during target configuration and multilib setup, especially for toolchains that support both full 64-bit and x32 outputs.

## Risks
Misordered inclusion or mismatched multilib expectations could leave the compiler defaulting to the wrong ABI. x32 is niche, so stale assumptions elsewhere in the target configuration are a maintenance risk.

## Test/Build Signals
Build-time tests should verify that the configured compiler defaults to x32 while still advertising bi-arch support for alternate modes.
