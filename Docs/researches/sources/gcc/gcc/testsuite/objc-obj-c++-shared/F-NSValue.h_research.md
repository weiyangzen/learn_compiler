# Research: sources/gcc/gcc/testsuite/objc-obj-c++-shared/F-NSValue.h

## Purpose
This header is the shared testsuite wrapper for `NSValue`. It lets tests include one stable file while the preprocessor decides whether to use the local GNUStep stub or the system Foundation header, avoiding known SDK-consumption issues on newer NeXT-runtime targets.

## Important APIs/Data Structures
The file declares no `NSValue` or `NSNumber` interfaces directly. Its key mechanism is the conditional import of `GNUStep/Foundation/NSValue.h` versus `<Foundation/NSValue.h>`.

The include guard text is notable: it reuses `_OBJC_F_NSSTRING_H_`, which is likely a copy-paste error in naming even though it still functions as a normal one-shot include guard. That is a structural detail worth recording because it could affect interactions if multiple wrappers were ever combined unusually.

## Control Flow
Like the other wrappers, preprocessing compares `__ENVIRONMENT_MAC_OS_X_VERSION_MIN_REQUIRED__` against `1090`. The local stub branch is chosen for newer Apple-target configurations, while the older branch imports the SDK header directly.

There is no runtime or semantic control flow beyond that selection. All meaningful declarations come from whichever imported backend header wins.

## Dependencies
The local dependency inside this subset is `GNUStep/Foundation/NSValue.h`, which also pulls in geometry and range support. The system dependency path is `<Foundation/NSValue.h>`.

The header additionally depends on target-version macro availability. Without that macro, branch behavior may become target- or compiler-specific.

## Integration Points
This wrapper helps tests that need object wrappers for primitive values, ranges, points, or numbers stay independent of the host SDK. It integrates with the rest of the GNUStep Foundation stub set when the local path is selected.

It is especially relevant for Objective-C++ parsing, where modern Apple headers sometimes expose constructs that are noisier than what the GCC testsuite wants to depend on.

## Risks
The reused include-guard name is the main local risk. If both `F-NSString.h` and `F-NSValue.h` were included in the same translation unit in a particular order, the shared macro name could cause one wrapper to suppress the other unexpectedly.

The same general version-gate and stub-divergence risks as the other wrappers also apply.

## Test/Build Signals
The PR90709 comment explains the compatibility intent. The duplicated include-guard macro is a maintenance signal because it looks accidental and could hide subtle inclusion-order bugs.

The build signal otherwise remains which import branch is taken. Successful downstream behavior means tests can reference `NSValue` declarations without host SDK fragility.
