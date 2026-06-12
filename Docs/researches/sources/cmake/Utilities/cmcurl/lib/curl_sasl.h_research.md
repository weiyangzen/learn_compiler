# Research: sources/cmake/Utilities/cmcurl/lib/curl_sasl.h
## Purpose
Defines curl's generic SASL state machine, mechanism flags, protocol callback table, and exported control functions. It is the main contract between protocol-specific auth code and the shared SASL engine.

## Important APIs/Data Structures
Important definitions include mechanism bits such as `SASL_MECH_LOGIN`, `SASL_MECH_GSSAPI`, `SASL_MECH_NTLM`, `SASL_MECH_OAUTHBEARER`, and the aggregate values `SASL_AUTH_NONE`, `SASL_AUTH_ANY`, and `SASL_AUTH_DEFAULT`. `saslstate` and `saslprogress` describe machine state and progress. `struct SASLproto` supplies protocol callbacks and limits, and `struct SASL` stores per-connection SASL state. Exported functions cover mechanism decoding, URL option parsing, initialization, selection checks, start/continue transitions, and blocked-auth diagnostics.

## Control Flow
The header captures the intended control model: protocols initialize a `struct SASL`, set offered mechanism bits, call `Curl_sasl_start()`, then feed server response codes into `Curl_sasl_continue()` until progress reaches `SASL_DONE`. The `SASLproto` callback table decouples transport syntax from auth-state transitions.

## Dependencies
It includes `bufref.h` and forward-declares `Curl_easy` and `connectdata`. The API depends on `bufref` ownership conventions for initial and continuation response payloads.

## Integration Points
Any protocol module that wants shared SASL behavior must implement a `SASLproto` vtable and embed/use a `struct SASL` per connection. The mechanism string macros also provide a common naming layer for parsing server capability banners and composing AUTH commands.

## Risks
The state and mechanism bitfields are dense, so protocol code can easily misconfigure or misinterpret them. Because the engine supports many mechanisms behind a single struct, partial initialization or inconsistent callback behavior can lead to hard-to-debug negotiation failures.

## Test/Build Signals
The header itself is always available, but real mechanism support depends on many build flags in the implementation and auth helpers. Tests should validate state transitions, callback sequencing, and the interplay between offered mechanisms, preferred mechanisms, and configured credentials.
