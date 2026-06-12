# Research: sources/gcc/libcody/server.cc

## Purpose
`sources/gcc/libcody/server.cc` implements libcody’s protocol request processor. It decodes request lines from the read buffer, validates connection state and arguments, dispatches to resolver callbacks, and emits structured response messages back into the write buffer.

## Important APIs/Data Structures
- `Cody::Server` is the primary class. The visible methods here include constructors/move assignment, `DirectProcess`, `ProcessRequests`, and several response emitters.
- `Detail::MessageBuffer` is the transport buffer abstraction used for both inbound and outbound message streams.
- The request dispatch table is a `RequestPair` array indexed in the same order as `enum RequestCode`, associating protocol strings like `"HELLO"` and `"MODULE-IMPORT"` with handler functions.
- Helper parser `ParseUnsigned` converts decimal strings to `unsigned`, returning `~0u` as an error sentinel.
- Response APIs are `ErrorResponse`, `OKResponse`, `ConnectResponse`, `PathnameResponse`, and `BoolResponse`.

## Control Flow
- Construction stores the resolver, sets the initial state to `READING`, and prepares the read buffer.
- `DirectProcess` swaps an external input buffer into the server, processes all requests, lets the resolver synchronize via `WaitUntilReady`, prepares the write buffer, and swaps the accumulated output back to the caller.
- `ProcessRequests` loops until the read buffer reaches end-of-stream. Each iteration lexes one logical request line into `words`.
- On a successful lex, the function scans the request table from high to low to find a matching verb. `HELLO` is special-cased as the only valid request before connection establishment; it may replace the active resolver via `ConnectRequest`.
- All other request types require the connected state and forward to resolver methods after argument-count and numeric-flag validation in small static wrapper functions.
- If lexing fails, no request matches, the connection state is wrong, or a handler returns an error, the function synthesizes a descriptive error string such as `"unrecognized '...'"`, `"not connected '...'"`, or `"error processing '...'"` plus `strerror(err)` when appropriate, and sends it through the resolver’s `ErrorResponse`.
- Response helpers encode protocol lines by appending typed words to the write buffer.

## Dependencies
- Includes `internal.hh` for `Server`, `Resolver`, `Flags`, `Detail::MessageBuffer`, and request-code definitions.
- Uses standard C++ `std::tuple`, `std::vector<std::string>`, and string handling, plus C APIs `strtoul`, `strerror`, and `errno`.
- Depends on resolver implementations such as `resolver.cc` for the semantics behind each validated request.

## Integration Points
- This is the central integration node between the wire protocol lexer/buffer layer and the resolver policy layer.
- The request wrappers translate protocol tokens into typed resolver calls, especially for version numbers and optional `Flags`.
- `DirectProcess` provides an in-memory processing path that can be used by tests or by non-socket transports, while the same core dispatch logic can also serve network-backed sessions.
- The response methods define the exact outbound protocol vocabulary used by peers: `ERROR`, `OK`, `HELLO`, `PATHNAME`, and `BOOL`.

## Risks
- The request-table scan is linear and relies on exact enum ordering matching the table initializer; adding new request codes without keeping them aligned would misdispatch.
- Error signaling uses a mix of negative return values for malformed requests and positive `errno` values for processing failures, which is compact but easy to misuse in new handlers.
- `ParseUnsigned` uses `strtoul` and accepts only exact decimal strings; malformed flag/version syntax becomes a protocol error rather than a richer diagnostic.
- Connection-state handling is strict: any pre-HELLO non-connect request or repeated HELLO is rejected, so protocol peers must sequence requests exactly.

## Test/Build Signals
- Protocol tests should cover successful handshake, all supported request verbs, malformed argument counts, invalid numeric values, unknown verbs, and pre-connection request rejection.
- `DirectProcess` is the obvious unit-test seam because it bypasses OS I/O and operates directly on message buffers.
- Good regression signals include exact output line forms for each response type and stable error wording for invalid requests.
- Build success depends on compatible declarations in `internal.hh` and on the presence of matching resolver methods for every dispatch wrapper.
