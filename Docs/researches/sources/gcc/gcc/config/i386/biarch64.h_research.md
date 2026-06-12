# Research: sources/gcc/gcc/config/i386/biarch64.h

## Purpose
Sets the initial i386 target defaults for a bi-arch compiler that should start in 64-bit mode.

## Important APIs/Data Structures
- `TARGET_64BIT_DEFAULT`
- `TARGET_BI_ARCH`
- Option masks `OPTION_MASK_ISA_64BIT` and `OPTION_MASK_ABI_64`

## Control Flow
There are no functions. The file must be included very early so these defaults are established before OS-specific headers optionally override other settings.

## Dependencies
Depends on the surrounding i386 target configuration system for the option mask definitions and the meaning of `TARGET_BI_ARCH`.

## Integration Points
This header participates in GCC configure-time target assembly. It affects multilib defaults and how later driver/spec logic interprets an otherwise unspecified ABI mode.

## Risks
Because the file is tiny and order-sensitive, incorrect inclusion order would silently produce the wrong default ABI. It also assumes downstream OS-specific headers understand the same bi-arch numbering scheme.

## Test/Build Signals
Target configuration tests should confirm that a compiler built with this header defaults to 64-bit codegen and still exposes bi-arch support.
