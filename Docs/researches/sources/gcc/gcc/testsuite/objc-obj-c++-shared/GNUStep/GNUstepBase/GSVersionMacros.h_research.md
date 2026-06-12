# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/GNUStep/GNUstepBase/GSVersionMacros.h

## Purpose
This header defines the version-gating and compiler-capability macros used across the GNUstep Base compatibility headers. It lets tests expose or hide declarations according to GNUstep, OpenStep, and Mac OS X API level conventions.

## Important APIs/data structures
C helpers or runtime shims: `gs_consumed`. Important macros/constants: `__GNUSTEP_GSVERSIONMACROS_H_INCLUDED_`, `NO_GNUSTEP`, `GS_OPENSTEP_V`, `GS_OSX_ADJUST`, `MAC_OS_X_VERSION_10_0`, `MAC_OS_X_VERSION_10_1`, `MAC_OS_X_VERSION_10_2`, `MAC_OS_X_VERSION_10_3`, `MAC_OS_X_VERSION_10_4`, `MAC_OS_X_VERSION_10_5`, `MAC_OS_X_VERSION_10_6`, `MAC_OS_X_VERSION_10_7`, and 39 more.

## Control flow
This file is primarily declarative. Control flow is pushed into the corresponding implementation files or generated tests that include this header.

## Dependencies
Local headers: `GNUstepBase/GSConfig.h`, `GSConfig.h`. System headers: `<Block.h>`, `<objc/blocks_runtime.h>`, `<ObjectiveC2/blocks_runtime.h>`. Key macros: `GS_OPENSTEP_V`, `GS_OSX_ADJUST`, `MAC_OS_X_VERSION_10_0`, `MAC_OS_X_VERSION_10_1`, `MAC_OS_X_VERSION_10_2`, `MAC_OS_X_VERSION_10_3`, `MAC_OS_X_VERSION_10_4`, `MAC_OS_X_VERSION_10_5`, `MAC_OS_X_VERSION_10_6`, `MAC_OS_X_VERSION_10_7`, and 29 more.

## Integration points
The header mirrors GNUstep Base API surface and is included by shared Objective-C/Objective-C++ tests to exercise parsing and compatibility behavior against GNUstep-style declarations.

## Risks
Key risks are macro-heavy compatibility code is sensitive to header-order and target-macro differences.

## Test/build signals
As a header, it is validated indirectly by the tests that include it.
