# Chunk Research: chunk_f82d13bb8122_0001

Source: `sources/ccache/src/third_party/cpp-httplib/httplib.h`  
Line range: 1-8133

## Scope

This chunk covers the beginning of the vendored single-header `cpp-httplib` implementation through `ClientImpl::send_with_content_provider`. It includes configuration macros, platform and optional dependency setup, most public HTTP/HTTPS server and client declarations, shared HTTP parsing/writing helpers, stream/socket abstractions, compression/decompression support, route matchers, static-file serving, the full server request path, and the start of the HTTP client send path.

The chunk ends immediately after constructing and sending a client request with a content provider. `ClientImpl::process_request` starts at line 8142 and is not included, so client response parsing after request transmission continues in the next chunk.

## Public APIs And Types

- Configuration macros define version `CPPHTTPLIB_VERSION` as `0.20.0` and defaults for keep-alive, connection/read/write timeouts, URI/header/body/range limits, socket flags, TCP_NODELAY, IPv6-only behavior, receive/compression buffer sizes, thread-pool sizing, and listen backlog.
- Platform setup abstracts sockets with `socket_t`, `socklen_t`, `ssize_t`, `INVALID_SOCKET`, `close_socket`, `read_socket`, and `send_socket`, with separate Windows and POSIX includes and behavior.
- Optional feature macros wire in OpenSSL, zlib, Brotli, and zstd support. These conditionally expose `SSLServer`, `SSLClient`, certificate verification APIs, digest auth helpers, and compression implementations.
- Core public data types include `Headers`, `Params`, `Request`, `Response`, `Result`, `MultipartFormData`, `ContentReader`, `DataSink`, `ContentProvider`, `ContentReceiver`, `Progress`, `Logger`, `SocketOptions`, `StatusCode`, and `Error`.
- `Server` exposes route registration for GET/POST/PUT/PATCH/DELETE/OPTIONS, content-reader variants for body-bearing methods, static directory mounting, MIME mappings, file request hooks, error/exception/pre/post routing hooks, `Expect: 100-continue` handling, logging, socket options, default headers, custom header writers, timeout/keep-alive settings, binding/listening/stopping, and custom task queue injection.
- `ClientImpl` exposes HTTP verbs with many overloads, request sending, socket inspection, default headers, header writer, socket/timing/auth/proxy/compression/decompression settings, follow-location behavior, interface binding, and OpenSSL-specific certificate options. `Client` is declared as a public wrapper over `ClientImpl`; its inline wrapper implementations are mostly outside this chunk.

## Control Flow

- Header parsing is line-oriented through `stream_line_reader`, which reads from a `Stream` until CRLF by default or LF if `CPPHTTPLIB_ALLOW_LF_AS_LINE_TERMINATOR` is enabled. `read_headers` validates maximum header line length and RFC-style field names/values before inserting into `Headers`.
- Request line parsing accepts a fixed set of methods, HTTP/1.0 or HTTP/1.1, strips fragments, decodes the path, and parses query parameters into `Request::params`.
- Server listen flow is `listen` or `bind_to_port`/`listen_after_bind` to `bind_internal`, `create_server_socket`, `listen_internal`, `accept`/`accept4`/`WSAAccept`, task queue enqueue, `process_and_close_socket`, keep-alive loop, then `process_request`.
- `Server::process_request` reads request line and headers, handles malformed requests, enforces URI length, sets connection-close state, records remote/local endpoint metadata, parses ranges, handles `Expect: 100-continue`, installs `Request::is_connection_closed`, calls `routing`, catches handler exceptions when exceptions are enabled, maps successful routes to `200` or `206`, resolves `Response::set_file_content`, checks invalid ranges, and writes either full content or an error/not-found response.
- `routing` runs the pre-routing handler first, then static-file handling for GET/HEAD, then optional content-reader handlers for POST/PUT/PATCH/DELETE before falling back to buffered body parsing, then dispatches normal method handlers.
- Body reading supports fixed `Content-Length`, chunked transfer coding with trailers, or read-until-close; it optionally decompresses gzip/deflate, Brotli, or zstd depending on compile-time support. Multipart bodies are parsed incrementally by `MultipartFormDataParser`; URL-encoded bodies are parsed into params after buffering.
- Response writing prepares range headers, compression, `Connection`/`Keep-Alive`, default `Content-Type`, `Content-Length`, HEAD-specific `Accept-Ranges`, and post-routing hooks, then writes response line/headers through a temporary `BufferStream` and streams the body or content provider.
- Static files are served by mapping files with `detail::mmap`, setting a content provider over the mapped bytes, assigning MIME type from user mappings or built-in extensions, and allowing a file-request hook for non-HEAD requests.
- Client send flow in this chunk is `send` to locked `send_`, socket liveness/reconnect, optional SSL/proxy setup when OpenSSL is enabled, default header injection, `process_socket`, `handle_request`, `write_request`, request body/provider streaming, redirect handling, and digest-auth retry handling. The actual client response read path is referenced but begins after this chunk.

## State And Ownership

- `Request` owns method/path/params/headers/body, endpoint metadata, multipart files, ranges, regex matches, path params, client callbacks, request content provider state, redirect/auth counters, and max-timeout start time.
- `Response` owns status/reason/headers/body/redirect location plus content-provider state, resource releaser, chunked-provider flag, success flag, and deferred file-content path/type. Its destructor calls the resource releaser with the provider success flag.
- `Server` owns the listening socket atomically, keep-alive and timeout settings, payload limit, decommission/running flags, static mount entries, MIME maps, route handler vectors, hook handlers, logger, socket options, default headers, and a custom header writer.
- `ThreadPool` owns worker threads, a job list, shutdown flag, max queued request count, condition variable, and mutex. `shutdown` sets the flag, notifies all workers, and joins every thread.
- `ClientImpl` owns immutable host/port strings, current socket plus socket/request mutexes, in-flight request counters used to guard socket close races, custom DNS mapping, default headers/header writer, authentication and proxy settings, timeout settings, keep-alive/follow-location flags, compression flags, interface binding, OpenSSL certificate settings when enabled, and logger.
- `SocketStream` owns a socket reference plus timeout values and an internal read buffer. `BufferStream` owns an in-memory string for staging generated request/response bytes. `mmap` owns OS-specific file mapping handles or file descriptors.

## Dependencies

- Standard library dependencies are broad: containers, regex, function callbacks, atomics, threading primitives, chrono, streams, random, memory, algorithms, and filesystem-related C/POSIX headers.
- OS dependencies include Winsock and Windows file mapping APIs on Windows; POSIX sockets, `poll`, `fcntl`, `mmap`, `getaddrinfo`, `getifaddrs`, Unix-domain sockets, peer credential APIs, and `SIGPIPE` handling on Unix-like platforms.
- Optional external libraries are OpenSSL for TLS and digest helpers, zlib for gzip/deflate, Brotli for br, and zstd for zstd compression.
- Server/client code depends heavily on internal `detail` helpers for URL/base64/query/range/multipart parsing, header validation, socket creation, MIME lookup, compression, streaming content providers, and route matching.

## Risks And Edge Cases

- This is a vendored single-header library; local edits risk diverging from upstream and affecting many call sites at once.
- `Server::set_keep_alive_max_count` accepts zero, but `process_server_socket_core` asserts the count is greater than zero.
- Header insertion uses `Headers` as an unordered multimap; repeated `set_header` calls append rather than replace in many paths, so consumers must be aware of duplicate headers and `id`-based lookup.
- `DataSink::xsputn` ignores the return value of `sink_.write` and always reports all bytes written to the stream layer.
- Accept-Encoding matching for response compression uses substring checks and TODO comments note it does not fully honor q-values such as `br;q=0`.
- `mmap::open` has complex empty-file handling. On POSIX, the empty-file branch sets `is_open_empty_file = true` but returns `false`, while `is_open()` can still report true afterward; this is subtle for static-file serving.
- Client socket lifetime is guarded by mutexes and assertions, but comments note races if sockets or SSL objects are closed while another thread is using them. Assertions catch misuse in debug builds only.
- Multipart parsing buffers partial data internally and enforces header length and file count limits, but malformed multipart state can cause `400` only after parser validity is checked.
- `get_bearer_token_auth` assumes an `Authorization` header with the `Bearer ` prefix and substrings by that prefix length without validating the prefix.
- Redirect handling changes POST-like methods to GET only for `303`; cross-scheme redirects depend on OpenSSL being compiled in for HTTPS targets.

## Unresolved Cross-Chunk References

- `ClientImpl::process_request` starts at line 8142, outside this chunk. It is the next critical piece for understanding how the request written here is paired with response-line/header/body parsing, decompression, response callbacks, progress callbacks, logging, and final `Error` mapping.
- `ClientImpl` HTTP verb overload implementations begin after this chunk, so the exact overload-to-`send_with_content_provider` mapping for GET/HEAD/POST/PUT/PATCH/DELETE/OPTIONS continues later.
- `Client` wrapper constructors and forwarding methods are declared here but implemented after line 9901, outside this chunk.
- OpenSSL-specific runtime implementations for `SSLServer`, `SSLClient`, TLS handshakes, certificate verification, proxy CONNECT, and SSL stream helpers are declared or partially referenced here but mostly continue in later lines.
- The file-level include guard, namespace closure, and final conditional cleanup are outside this chunk because the source file continues to line 10497.
