# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/objc-test-suite-next-encode-assist.h

## Purpose
This header declares the struct-layout and type-encoding helpers used when the NeXT runtime lacks GNU libobjc's public encoding API. It is the compatibility contract consumed by several execute tests.

## Important APIs/data structures
Important macros/constants: `_OBJC_TEST_SUITE_NEXT_ENCODE_ASSIST_H_`, `_C_LNG_LNG`, `_C_ULNG_LNG`, `_C_ATOM`, `_C_BOOL`, `NULL`, `_C_CONST`, `_C_IN`, `_C_INOUT`, `_C_OUT`, `_C_BYCOPY`, `_C_BYREF`, and 10 more.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
Local headers: `next-abi.h`. System headers: `<objc/runtime.h>`, `<objc/objc-runtime.h>`. Key macros: `_C_LNG_LNG`, `_C_ULNG_LNG`, `_C_ATOM`, `_C_BOOL`, `_C_CONST`, `_C_IN`, `_C_INOUT`, `_C_OUT`, `_C_BYCOPY`, `_C_BYREF`, and 10 more.

## Integration points
The file plugs directly into the shared Objective-C testsuite support layer under `objc-obj-c++-shared` and is reused by execute or runtime-compatibility tests rather than by production library code.

## Risks
Key risks are runtime-version branching can drift if platform macros change.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
