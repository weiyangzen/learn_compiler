# Research: sources/gcc/gcc/testsuite/gcc.dg/torture/hardbool.c

## Purpose
This file validates GCC's `hardbool` attribute behavior for `hardbool.c`. It checks that non-standard encoded booleans preserve the intended true and false bit patterns across expressions, storage, and conversions.

## Important APIs/Data Structures
Important data structures are `hbool`, `zbool`, `hs`; important APIs are `f`, `g`, `h`, `h2`, `hsx`, `ghs`, `add1`, `preinc`, `postinc`, `sub1`, `predec`, `postdec`, `check_pfalse`, `check_ptrue`, `check_vfalse`, `check_vtrue`, `main`. Attribute spellings like `hardbool` and `__hardbool__` are central because they define the custom encoding under test. Functions: `f`, `g`, `h`, `h2`, `hsx`, `ghs`, `add1`, `preinc`, `postinc`, `sub1`, `predec`, `postdec`. Types/aggregates: `hbool`, `zbool`, `hs`. Macros: `basetype`, `falseval`, `trueval`.

## Control Flow
The test builds encoded boolean objects, feeds them through operators, parameter passing, bit-fields, and increment or decrement operations, and then asserts both semantic truth values and underlying stored bytes.

## Dependencies
Direct includes: `assert.h`.

## Integration Points
Integration points include C front-end type checking for custom boolean encodings, middle-end handling of boolean operations, and target ABI code generation for argument passing and bit-field layout. Relevant DejaGnu hooks include `dg-do run `.

## Risks
The main risk is normalization at the wrong time: GCC could preserve logical truth while losing the prescribed representation, mishandle promotions, or miscompile bit-field accesses and arithmetic updates.

## Test/Build Signals
This file is exercised in `run` mode. Test signals are runtime assertions, optional macro overrides supplied by companion wrappers, and DejaGnu run directives that expect the encoded values to survive full optimization.
