# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/hardbool-ai.c

## Purpose
This file validates GCC's `hardbool` attribute behavior for `hardbool-ai.c`. It checks that non-standard encoded booleans preserve the intended true and false bit patterns across expressions, storage, and conversions.

## Important APIs/Data Structures
Important data structures are none beyond the translation unit itself; important APIs are none beyond the translation unit itself. Attribute spellings like `hardbool` and `__hardbool__` are central because they define the custom encoding under test. Macros: `basetype`, `NO_BITFIELDS`.

## Control Flow
The test builds encoded boolean objects, feeds them through operators, parameter passing, bit-fields, and increment or decrement operations, and then asserts both semantic truth values and underlying stored bytes.

## Dependencies
Direct includes: `hardbool.c`. Local test helpers: `hardbool.c`.

## Integration Points
Integration points include C front-end type checking for custom boolean encodings, middle-end handling of boolean operations, and target ABI code generation for argument passing and bit-field layout. Relevant DejaGnu hooks include `dg-do run `, `dg-require-effective-target sync_int_long `.

## Risks
The main risk is normalization at the wrong time: GCC could preserve logical truth while losing the prescribed representation, mishandle promotions, or miscompile bit-field accesses and arithmetic updates.

## Test/Build Signals
This file is exercised in `run` mode. Test signals are runtime assertions, optional macro overrides supplied by companion wrappers, and DejaGnu run directives that expect the encoded values to survive full optimization.
