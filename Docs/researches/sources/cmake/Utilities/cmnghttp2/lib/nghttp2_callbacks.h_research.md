# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_callbacks.h

## Purpose
This header defines the internal callback table used by nghttp2 sessions. It groups the application-provided hooks that drive transport I/O, frame lifecycle observation, header handling, extension framing, diagnostics, and entropy sourcing.

## Important APIs/Data Structures
- `struct nghttp2_session_callbacks` is the core data structure. It contains function pointers for:
  - transport send/receive in deprecated and current forms,
  - frame receive/send hooks,
  - invalid frame and invalid header hooks,
  - stream close and begin-headers notifications,
  - padding and data-read-length negotiation,
  - extension pack/unpack hooks,
  - extension chunk receive,
  - error callbacks in deprecated and current forms,
  - random byte generation.
- Field comments describe when each callback is invoked and whether newer alternatives supersede deprecated entries.
- The implementation file provides allocation and setter helpers for these fields.

## Control Flow
The header itself is declarative, but it reveals session-level control flow: session receive paths call frame and header callbacks as parsing advances; session send paths consult send, padding, and data-source callbacks before transmission; extension handling routes through pack/unpack hooks; error and close notifications are emitted as terminal or exceptional paths occur. Null fields represent disabled hooks.

## Dependencies
- `<nghttp2/nghttp2.h>` for all callback typedefs and public frame/value types.
- Optional `config.h` inclusion under `HAVE_CONFIG_H`.

## Integration Points
- `nghttp2_callbacks.c` allocates and populates this struct.
- Session code elsewhere stores one of these structs and dispatches through it during HTTP/2 state-machine execution.
- The presence of extension callbacks ties this header to `nghttp2_frame.*` and any session logic that handles ALTSVC, ORIGIN, PRIORITY_UPDATE, or custom extension payloads.

## Risks
- The structure mixes deprecated and preferred callback slots, so callers need a clear policy about which variant they populate.
- Because this is an internal struct rather than an opaque handle, field ordering and naming become ABI-sensitive inside the bundled library build.
- Some callbacks are optional by design; downstream code must consistently null-check before invocation.

## Test/Build Signals
- The detailed field comments indicate expected dispatch timing, which is the basis for behavior-focused tests in session code.
- Backward-compatibility fields suggest regression testing across old and new callback APIs is important even though this header itself contains no executable logic.
