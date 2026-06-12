# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/objc-test-suite-types.h

## Purpose
This header normalizes a small set of testsuite typedefs across GNU and NeXT runtimes. Its main job is to define a compatible constant-string class-reference type and a predictable `nil` spelling.

## Important APIs/data structures
Important macros/constants: `_OBJC_TEST_SUITE_TYPES_H_`, `NULL`.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
Local headers: `next-abi.h`. System headers: `<objc/runtime.h>`, `<objc/objc-runtime.h>`.

## Integration points
The file integrates into GCC's Objective-C testsuite as shared support code for multiple testcases in the same directory family.

## Risks
Key risks are runtime-version branching can drift if platform macros change.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
