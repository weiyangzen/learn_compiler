# Research: sources/cmake/Tests/RunCMake/XcodeProject-Device/DeploymentTarget.c

## Purpose
Compile-time assertion source for the Xcode deployment-target scenario. It checks Apple SDK preprocessor macros against the exact minimum versions expected for the active platform.

## Important APIs/Data Structures
Uses `Availability.h`, `TargetConditionals.h`, platform macros such as `TARGET_OS_OSX` and `__IPHONE_OS_VERSION_MIN_REQUIRED`, and preprocessor `#error` directives as the validation mechanism.

## Control Flow
A chain of `#if` / `#elif` branches chooses the active platform macro set and compares the corresponding minimum-version macro to the expected constant. Any mismatch becomes a compile-time `#error`; otherwise the file defines `foo()` normally.

## Dependencies
Depends on the deployment target and SDK selected by `DeploymentTarget.cmake` and the Xcode toolchain headers.

## Integration Points
Compiled into the `myFramework` target created by `DeploymentTarget.cmake`.

## Risks
Preprocessor constants can shift with SDK evolution, so this file is a direct regression guard against unwanted deployment-target translation changes.

## Test/Build Signals
The absence of compile-time `#error` diagnostics is the success signal; any mismatch stops the build immediately with a platform-specific message.
