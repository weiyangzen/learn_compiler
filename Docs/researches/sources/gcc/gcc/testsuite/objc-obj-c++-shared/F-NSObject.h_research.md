# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/F-NSObject.h

## Purpose
This wrapper gives tests a stable way to import `NSObject` semantics without binding directly to whichever Foundation implementation is present on the host. Like the sibling `F-*` wrappers, it specifically exists to avoid newer NeXT-runtime headers that GCC tests historically could not consume reliably.

## Important APIs/Data Structures
The file exports no protocol or class members itself. Its key API is the conditional import of `GNUStep/Foundation/NSObject.h` versus the system `<Foundation/NSObject.h>`.

The include guard `_OBJC_F_NSOBJECT_H_` is the local structural element that prevents repeated processing. That is important because `NSObject` is the base type for most Objective-C interfaces and is often pulled in transitively.

## Control Flow
Preprocessor control flow chooses the local stub for minimum macOS versions `>= 1090`, otherwise the system Foundation header. There is no additional logic or declaration layering.

This means every downstream `NSObject` method, protocol, macro, and root-class behavior depends on which branch the wrapper takes during preprocessing.

## Dependencies
Within the listed files, the local dependency is `GNUStep/Foundation/NSObject.h`. The alternate dependency path is the platform Foundation framework and Objective-C runtime headers outside this subset.

The header also depends on `__ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__` being meaningful for the build configuration.

## Integration Points
This wrapper is central to the shared Foundation shim layer because many other wrappers and stubs eventually depend on `NSObject`. When the GNUStep branch is chosen, it anchors the class hierarchy and common protocols for the rest of the local Foundation subset.

For tests, that means one include can provide consistent root-object semantics across diverse targets and toolchain setups.

## Risks
If the GNUStep stub’s `NSObject` surface differs materially from Apple’s current SDK, tests may compile under the local branch but not reflect modern SDK behavior exactly. The inverse risk also exists: using the system header on older targets may expose declarations the testsuite did not intend to rely on.

Because the file is only a redirector, downstream errors may obscure the real source of a mismatch.

## Test/Build Signals
The wrapper’s existence and PR90709 comment are the main maintenance signals. There are no runtime signals here; the important build signal is whether the preprocessor chooses the GNUStep local branch or the system Foundation branch.

Tests that consume this wrapper successfully should parse `NSObject`-based declarations consistently in both Objective-C and Objective-C++ modes.
