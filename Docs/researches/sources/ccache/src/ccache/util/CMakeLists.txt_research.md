# Research: sources/ccache/src/ccache/util/CMakeLists.txt

## Purpose
Defines the util-layer source inventory compiled into `ccache_framework`.

## Important APIs/data structures
The script maintains the `sources` list, conditionally appending either `winnamedpipeclient.cpp` or `unixsocketclient.cpp`, and globs all headers before calling `target_sources`.

## Control flow
The file assembles a baseline list of common utility implementations, adds the platform-specific IPC transport source based on `WIN32`, then attaches both sources and headers to the target.

## Dependencies
Depends on an existing `ccache_framework` CMake target and a standard CMake platform variable environment.

## Integration points
This build script supplies utility dependencies used throughout storage, process, filesystem, and IPC code. The platform-specific transport choice here feeds directly into `BufferedIpcChannelClient` users.

## Risks
As with the remote CMake file, `file(GLOB headers *.hpp)` makes source inventory updates implicit. Platform-specific omissions here would break remote helper IPC at link time.

## Test/build signals
Successful builds on both Windows and POSIX validate the IPC transport selection logic. The breadth of listed sources shows this directory is foundational infrastructure rather than an optional module.
