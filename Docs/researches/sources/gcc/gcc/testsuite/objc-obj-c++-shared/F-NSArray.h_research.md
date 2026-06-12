# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/F-NSArray.h

## Purpose
This wrapper header gives GCC tests a stable include point for `NSArray` declarations while avoiding problematic Apple SDK headers on newer NeXT-runtime targets. It is part of the shared Objective-C / Objective-C++ testsuite compatibility layer introduced for the PR90709 header-consumption issue.

## Important APIs/Data Structures
The file exports no Objective-C interfaces directly. Its substantive behavior is the conditional `#import` that selects either the bundled `GNUStep/Foundation/NSArray.h` stub or the system `<Foundation/NSArray.h>`.

The include guard `_OBJC_F_NSARRAY_H_` is the only local declaration-level structure. It prevents duplicate imports when tests include multiple wrapper headers.

## Control Flow
Preprocessor evaluation of `__ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__` determines the import path. Targets with minimum macOS version `>= 1090` use the local stub; older targets fall back to the platform Foundation header.

There is no runtime or semantic control flow beyond that import routing. The header exists purely to shape which declarations the compiler sees.

## Dependencies
This file depends on the same Apple-target macro as the other `F-*` wrappers. Within the listed sources, its local dependency is `GNUStep/Foundation/NSArray.h`, which carries the actual array API surface used by tests.

If the branch goes to the system header, the dependency escapes this subset and becomes the host SDK. That is intentional and is exactly what the wrapper abstracts away for tests.

## Integration Points
Tests that want `NSArray` semantics should include this wrapper rather than a raw SDK path. That lets the same source compile in environments where Apple Foundation is either unavailable or too modern for the testsuite’s parser assumptions.

It also coordinates with sibling wrappers such as `F-NSObject.h` and `F-NSString.h`, enabling a consistent local Foundation namespace when the GNUStep branch is selected.

## Risks
As with the other wrappers, the version threshold may become stale as host SDK behavior evolves. The GNUStep stub may expose only the subset of `NSArray` needed by tests, so code assuming full Cocoa coverage could compile differently depending on branch selection.

Because the file has no own declarations, branch-selection mistakes manifest downstream and may look like missing methods or macro mismatches rather than wrapper failures.

## Test/Build Signals
The PR90709 workaround comment is the main historical signal. Build-time behavior is visible through which import path the preprocessor resolves, not through DejaGnu markers.

In practice, a successful signal is that tests requiring `NSArray` parse cleanly in Objective-C and Objective-C++ mode without being blocked by host SDK incompatibilities.
