# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/runtime.h

## Purpose
This wrapper provides a single include path for Objective-C runtime APIs in the testsuite. It chooses the real GNU runtime headers when available and patches older NeXT runtimes with local compatibility shims when they are not.

## Important APIs/data structures
C helpers or runtime shims: `class_conformsToProtocol`, `protocol_getMethodDescription`. Important macros/constants: `_TESTSUITE_RUNTIME_H_`.

## Control flow
Executable control flow lives in the helper functions defined here. The main routines are `class_conformsToProtocol`, `protocol_getMethodDescription`.

## Dependencies
Local headers: `next-abi.h`. System headers: `<objc/runtime.h>`, `<objc/objc-class.h>`, `<objc/objc-runtime.h>`, `<objc/Protocol.h>`.

## Integration points
The file plugs directly into the shared Objective-C testsuite support layer under `objc-obj-c++-shared` and is reused by execute or runtime-compatibility tests rather than by production library code.

## Risks
Key risks are runtime-version branching can drift if platform macros change.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
