# Research: sources/cmake/Utilities/cmlibuv/src/unix/darwin-proctitle.c

## Purpose
This file implements macOS process-title updates. On iPhone targets it falls back to thread naming; on desktop Darwin it dynamically loads CoreFoundation and LaunchServices symbols to update the application display name visible to the system.

## Important APIs/Data Structures
- `int uv__set_process_title(const char* title)` is the sole API.
- The implementation uses dynamically resolved CoreFoundation/LaunchServices function pointers such as `CFStringCreateWithCString`, `CFBundleGetBundleWithIdentifier`, `_LSGetCurrentApplicationASN`, and `_LSSetApplicationInformationItem`.
- `darwin-stub.h` supplies the opaque CoreFoundation and FSEvents type declarations needed to compile without directly including Apple framework headers.

## Control Flow
- On `TARGET_OS_IPHONE`, the function simply delegates to `uv__thread_setname(title)`.
- On desktop Darwin, it `dlopen()`s ApplicationServices and CoreFoundation, resolves the needed symbols, fetches the LaunchServices bundle, looks up the current application ASN, checks into LaunchServices, and finally sets the display name key to the requested title.
- It always closes any loaded framework handles on exit and maps common failure points to `UV_ENOENT`, `UV_EBUSY`, or `UV_EINVAL`.
- It also best-effort sets the thread name after updating the app display name.

## Dependencies
- Internal headers: `uv.h`, `internal.h`, and on non-iPhone builds `darwin-stub.h`.
- System frameworks accessed indirectly through `dlfcn.h` and dynamic symbol lookup.
- `TargetConditionals.h` controls iPhone versus desktop logic.

## Integration Points
- Generic macOS process-title APIs use this helper when they need the GUI-visible application name updated rather than only thread/process internals.
- The dynamic-loading approach avoids hard link-time coupling to private or optional framework symbols.

## Risks
- The code depends on private or semi-private LaunchServices entry points resolved by string name; OS updates can break it without compile-time warnings.
- Desktop and iPhone behavior diverge sharply, so changes must preserve both semantics.
- Error handling is intentionally defensive because many symbols may be absent on certain macOS versions or runtime environments.

## Test/Build Signals
- The file is macOS-only and gated by `TargetConditionals.h`.
- Dynamic loading instead of direct linking is a strong signal that compatibility across Darwin releases is a build concern.
