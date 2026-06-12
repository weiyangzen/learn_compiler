# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/GNUstepBase/GSObjCRuntime.h

## Purpose
This header is GNUstep Base's Objective-C runtime abstraction layer. It consolidates runtime feature tests, compatibility macros, and exported helper declarations so the shared tests can talk to either GNU libobjc or NeXT-style runtimes through one surface.

## Important APIs/data structures
Important macros/constants: `__GSObjCRuntime_h_GNUSTEP_BASE_INCLUDE`, `_C_ATOM`, `_F_CONST`, `_F_IN`, `_F_OUT`, `_F_INOUT`, `_F_BYCOPY`, `_F_ONEWAY`, `_C_CONST`, `_C_IN`, `_C_INOUT`, `_C_OUT`, and 11 more.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
Local headers: `GSVersionMacros.h`, `GSConfig.h`. System headers: `<stdio.h>`, `<objc/objc.h>`, `<objc/objc-class.h>`, `<objc/objc-runtime.h>`, `<objc/runtime.h>`, `<objc/objc-api.h>`, `<objc/encoding.h>`, `<ObjectiveC2/objc/runtime.h>`. Key macros: `_C_ATOM`, `_F_CONST`, `_F_IN`, `_F_OUT`, `_F_INOUT`, `_F_BYCOPY`, `_F_ONEWAY`, `_C_CONST`, `_C_IN`, `_C_INOUT`, and 10 more.

## Integration points
The header mirrors GNUstep Base API surface and is included by shared Objective-C/Objective-C++ tests to exercise parsing and compatibility behavior against GNUstep-style declarations.

## Risks
Key risks are macro-heavy compatibility code is sensitive to header-order and target-macro differences.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
