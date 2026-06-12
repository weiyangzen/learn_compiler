# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/F-NSAutoreleasePool.h

## Purpose
This header is the shared testsuite shim for `NSAutoreleasePool`. It provides a single import name that either reaches the host Foundation framework or the bundled GNUStep pool stub, depending on the target SDK version and the PR90709 compatibility policy.

## Important APIs/Data Structures
There are no direct class declarations here. The key interface is the preprocessor selection between `GNUStep/Foundation/NSAutoreleasePool.h` and `<Foundation/NSAutoreleasePool.h>`.

The include guard `_OBJC_F_NSAUTORELEASEPOOL_H_` ensures idempotent inclusion. That matters because many test support headers include memory-management facilities transitively.

## Control Flow
The header’s only control path is the version-gated `#if __ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__ >= 1090`. Newer Apple-targeted environments are forced onto the local GNUStep stub, while older environments defer to the system SDK.

This routing occurs before any Objective-C interface parsing, so it directly controls which autorelease-pool model the compiler sees.

## Dependencies
The local dependency is `GNUStep/Foundation/NSAutoreleasePool.h`, which defines the pool class and its thread-local bookkeeping structures. The alternative dependency is the host Foundation SDK.

The wrapper also depends on the compiler or target headers defining the macOS minimum-version macro used in the condition.

## Integration Points
This file integrates tests that mention `NSAutoreleasePool` with the broader wrapper/stub ecosystem. It aligns with `GNUstep.h`, `NSObject.h`, and other GNUStep Foundation stubs when the local branch is active, preserving a coherent non-SDK environment for tests.

It is especially relevant for memory-management or ARC-compatibility test cases that need pool syntax but should not bind directly to whatever SDK happens to be installed on the build host.

## Risks
Differences between Apple’s modern pool APIs and the reduced GNUStep stub surface can change what tests are able to compile. The version gate also assumes the incompatibility boundary is well represented by `1090`, which may not hold indefinitely.

If the macro is absent or unusual on a target, behavior may depend on preprocessor defaults rather than explicit intent.

## Test/Build Signals
The PR90709 comment explains why the wrapper exists. There are no DejaGnu directives here; build behavior is signaled by import resolution and by whether downstream code sees the GNUStep or SDK declaration set.

Within this subset, successful integration is indicated by clean parsing of pool-related tests under both Objective-C and Objective-C++ front ends.
