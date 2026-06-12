# Research: sources/cmake/Utilities/cmcurl/lib/mqtt.h

## Purpose
Declares the public protocol entry points for curl's MQTT support so the rest of the library can register or reference the MQTT and MQTTS protocol handlers.

## Important APIs/Data Structures
- `extern const struct Curl_protocol Curl_protocol_mqtt;`
- `extern const struct Curl_protocol Curl_protocol_mqtts;` behind `USE_SSL`.
- No local structs or enums are defined here; this header is intentionally a thin declaration surface.

## Control Flow
- There is no executable control flow in the header.
- Consumers include the header to gain access to protocol vtable symbols that are defined in `mqtt.c`.

## Dependencies
- Depends on the forward-declared `struct Curl_protocol` type coming from the surrounding curl build.
- Build visibility is gated by `CURL_DISABLE_MQTT`, and secure MQTT visibility is gated again by `USE_SSL`.

## Integration Points
- `multi.c` and protocol registration code can use these symbols to dispatch MQTT work through curl's generic connection and transfer machinery.
- The header pairs directly with `mqtt.c`; it does not define an independent abstraction layer.

## Risks
- Because the header only exports symbols, the main risk is configuration mismatch: code that assumes MQTTS exists must respect `USE_SSL`, and code that assumes MQTT exists must respect `CURL_DISABLE_MQTT`.
- The lack of local documentation means callers need to understand the `struct Curl_protocol` contract elsewhere.

## Test/Build Signals
- Compiles to an empty declaration surface when `CURL_DISABLE_MQTT` is enabled.
- The split MQTT/MQTTS declarations mirror the build-time feature matrix and are the primary build signal in this file.
- No tests or unit annotations are present in the header itself.
