# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/next-abi.h

## Purpose
This header derives which NeXT Objective-C ABI and API variant is active from target macros. Shared runtime wrappers use it to decide whether to include the modern runtime interfaces or emulate the older ones.

## Important APIs/data structures
Important macros/constants: `_OBJC_NEXT_ABI_H_`, `NEXT_OBJC_USE_NEW_INTERFACE`, `NEXT_OBJC_ABI_VERSION`.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
Key macros: `NEXT_OBJC_USE_NEW_INTERFACE`, `NEXT_OBJC_ABI_VERSION`.

## Integration points
The file integrates into GCC's Objective-C testsuite as shared support code for multiple testcases in the same directory family.

## Risks
Key risks are runtime-version branching can drift if platform macros change.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
