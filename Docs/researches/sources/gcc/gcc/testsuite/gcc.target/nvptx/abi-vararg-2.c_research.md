# Research: sources/gcc/gcc/testsuite/gcc.target/nvptx/abi-vararg-2.c

## Purpose
va args, promoted as regular knr args. The active entry points are `chars`.

## Important APIs/Data Structures
Defined functions: `chars`. Important types or tagged objects: `ti`, `echar`, `eshort`, `eint`, `a`. Builtin or runtime touchpoints: `__builtin_va_list`, `__builtin_va_start`, `__builtin_va_arg`, `__builtin_abort`, `__builtin_va_end`. Attributes explicitly exercised include `noinline`, `mode(TI`.

## Control Flow
`chars` walks a variable-argument list, validates the extracted values, and aborts on ABI-visible mismatches.

## Dependencies
Option-sensitive behavior is driven by `{ dg-additional-options "-Wno-pedantic -Wno-long-long -fshort-enums" }`.

## Integration Points
The file plugs directly into the NVPTX backend path for calling convention and varargs lowering.

## Risks
The test is narrow by design and may not detect regressions outside the specific backend decision point it exercises.

## Test/Build Signals
Mode: { dg-do run }. Options: { dg-additional-options "-Wno-pedantic -Wno-long-long -fshort-enums" }.
