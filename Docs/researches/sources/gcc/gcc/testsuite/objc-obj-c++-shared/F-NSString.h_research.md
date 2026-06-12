# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/F-NSString.h

## Purpose
This file is the testsuite wrapper for `NSString`. It shields GCC tests from incompatible host Foundation headers by redirecting imports to the bundled GNUStep `NSString` stub on newer Apple-targeted environments.

## Important APIs/Data Structures
The header has no direct `NSString` declarations. Its substantive content is the conditional `#import` that selects either `GNUStep/Foundation/NSString.h` or the platform `<Foundation/NSString.h>`.

The include guard `_OBJC_F_NSSTRING_H_` provides single-inclusion behavior. That is important because string-related declarations are widely used throughout the shared test headers.

## Control Flow
The entire file is preprocessor routing. If the minimum required macOS version is at least `1090`, tests see the local GNUStep `NSString` declarations; otherwise they see the host SDK declarations.

This early branch determines not only the `NSString` API surface but also associated typedefs and dependent includes pulled in by the selected header.

## Dependencies
Inside the listed subset, the local dependency is `GNUStep/Foundation/NSString.h`. On the other branch, dependency resolution leaves the subset and uses the installed Foundation SDK.

The wrapper also relies on the target macro `__ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__` to be set in a way that matches the intended compatibility boundary.

## Integration Points
Many tests need `NSString` literals, formatting, and method declarations without caring whether the environment is Cocoa or GNUStep. This wrapper is the bridge that makes that possible while keeping test sources stable.

It also composes with wrappers such as `F-NSArray.h` and `F-NSObject.h`, ensuring the same Foundation family is used consistently when the local stub path is taken.

## Risks
Because the local stub is intentionally partial and compatibility-focused, it may not track every modern SDK addition. That is usually acceptable for tests but can produce discrepancies if a case starts assuming newer Apple-only declarations.

The version gate is also a maintenance risk if the real incompatibility window changes over time.

## Test/Build Signals
The PR90709 workaround comment is the main clue to intended behavior. Build results depend on import resolution, not on any explicit test directive in this file.

A healthy signal is that downstream tests using `NSString` parse identically enough across target setups to keep the GCC testsuite stable.
