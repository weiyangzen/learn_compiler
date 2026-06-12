# Research: sources/gcc/gcc/config/i386/xm-cygwin.h

## Purpose
This host configuration header provides the minimal GCC host override needed for Cygwin on Windows NT.

## Important APIs/Data Structures
- It defines a single host macro: `HOST_EXECUTABLE_SUFFIX ".exe"`.

## Control Flow
There is no executable control flow. GCC's host build picks up this macro during configuration/header inclusion and uses it when constructing executable names.

## Dependencies
The file depends on GCC host-side consumers that consult `HOST_EXECUTABLE_SUFFIX`. It intentionally assumes the rest of the host environment behaves like the generic Unix-like Cygwin layer.

## Integration Points
It participates in the host-configuration layer rather than the target backend. Driver, build helpers, and tool lookup logic inherit the `.exe` suffix from this header.

## Risks
The file is simple, but that simplicity is itself a contract: if Cygwin ever needed more host-specific overrides, this header would be too weak. Wrong suffix handling would break tool discovery and produced executable naming.

## Test/Build Signals
There is no local test logic. The signal is purely build-time: host tools and generated executables must resolve with `.exe` names under a Cygwin-hosted GCC build.
