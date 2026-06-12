# Research: sources/cmake/Utilities/cmlibuv/src/unix/darwin-stub.h

## Purpose
This header provides minimal opaque type declarations and constants for selected CoreFoundation and FSEvents APIs on Darwin. It lets libuv compile against those interfaces without including the full Apple framework headers.

## Important APIs/Data Structures
- Opaque forward declarations: `CFArrayCallBacks`, `CFRunLoopSourceContext`, and `FSEventStreamContext`.
- Typedefs for CoreFoundation/FSEvents scalar and pointer-like types such as `CFStringRef`, `CFRunLoopRef`, `FSEventStreamRef`, `CFAbsoluteTime`, and `FSEventStreamEventId`.
- Concrete struct definitions for `CFRunLoopSourceContext` and `FSEventStreamContext`, enough for libuv to populate callback contexts.
- Constant definitions for UTF-8 encoding, `noErr`, FSEvents creation flags, and event-flag bitmasks.

## Control Flow
- There is no executable control flow; the file exists to satisfy compile-time type and constant requirements.
- Downstream Darwin code uses these declarations when dynamically loading or interacting with CoreFoundation/FSEvents symbols.

## Dependencies
- Only `<stdint.h>`.
- Consumers include this header instead of the heavyweight Apple framework headers when possible.

## Integration Points
- `darwin-proctitle.c` uses the CF typedefs and constants defined here.
- FSEvents-related Darwin backend code elsewhere in libuv can populate `CFRunLoopSourceContext` or inspect `kFSEventStreamEventFlag*` values using these declarations.

## Risks
- These are hand-maintained stub declarations; if Apple changes ABI-relevant layouts or constants, libuv could compile but behave incorrectly.
- Because the header intentionally avoids direct framework headers, drift can go unnoticed until runtime on Darwin.

## Test/Build Signals
- The file is a portability shim: successful compilation without direct Apple framework includes is its main purpose.
- The narrow struct definitions indicate libuv only relies on a small subset of the full framework ABI.
