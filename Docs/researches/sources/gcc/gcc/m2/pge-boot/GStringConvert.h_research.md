# Research: sources/gcc/gcc/m2/pge-boot/GStringConvert.h

## Purpose
This header defines the public numeric conversion API for gm2 bootstrap code using `DynamicStrings_String`. It covers both parsing and formatting for integral and floating-point types, plus presentation-oriented rounding helpers.

## Important APIs/Data Structures
The central type dependency is `DynamicStrings_String` from `GDynamicStrings.h`. The exported API includes typed integer/cardinal conversion pairs, shorthand wrappers like `stoi`/`stoc`, long-real parsing and formatting, and `ToSigFig`/`ToDecimalPlaces`.

## Control Flow
There is no executable control flow in the header, but the declarations imply two main usage patterns: parse strings into numeric values with a `found` out-parameter, or produce new dynamic strings from numeric inputs with explicit width, padding, base, and case controls.

## Dependencies
The header includes `GDynamicStrings.h`, `stdbool.h`, and standard gm2 linkage boilerplate. It deliberately avoids exposing the lower-level dtoa or libc dependencies used by the implementation.

## Integration Points
This header is the stable surface over [GStringConvert.cc](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/m2/pge-boot/GStringConvert.cc). Any module already working in gm2 dynamic strings can use it without converting through fixed buffers.

## Risks
The API is wide and parameter-rich, which increases misuse risk, especially around `base`, `width`, `padding`, and the ownership expectations of returned `DynamicStrings_String` values. The header also does not reveal that some implementation paths are incomplete or fragile.

## Test/Build Signals
The primary build signal is stable compatibility with `DynamicStrings_String`. Runtime validation should stress every declared family because the implementation is heterogeneous and mixes recursive formatting, manual parsing, and delegated floating-point helpers.
