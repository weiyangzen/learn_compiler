# Research: sources/ccache/src/third_party/cpp-httplib/httplib.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_f82d13bb8122_0001: lines 1-8133
- chunk_3ef83b81fef5_0002: lines 8134-10497

## Synthesized Findings

### chunk_f82d13bb8122_0001 lines 1-8133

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


### chunk_3ef83b81fef5_0002 lines 8134-10497

# Chunk Research: chunk_3ef83b81fef5_0002

Source path: `sources/ccache/src/third_party/cpp-httplib/httplib.h`
Line range: 8134-10497

## Scope

This chunk covers the tail of `ClientImpl` request/response handling, the overload-heavy HTTP verb API for `ClientImpl`, client configuration setters, OpenSSL-backed stream/server/client implementations under `CPPHTTPLIB_OPENSSL_SUPPORT`, and the public `Client` wrapper methods that forward to an owned `ClientImpl` or `SSLClient`.

## APIs

- `ClientImpl::adjust_host_string` wraps hosts containing `:` in brackets, preserving IPv6 literal formatting for host-and-port use.
- `ClientImpl::process_request` performs the core client exchange on an existing `Stream`: `write_request`, optional SSL peer-close detection, response-line/header reads, body handling, content receiver/progress callback dispatch, decompression via `detail::read_content`, redirect body suppression, and logger invocation.
- `ClientImpl::get_multipart_content_provider` creates a stateful `ContentProviderWithoutLength` that streams fixed multipart items first, then provider-backed multipart items, then the terminating boundary.
- `ClientImpl::process_socket` and `ClientImpl::is_ssl` are virtual hooks for plain HTTP; the SSL subclass overrides both later in this chunk.
- `ClientImpl` HTTP verb overloads build `Request` objects or delegate into `send_with_content_provider`: `Get`, `Head`, `Post`, `Put`, `Patch`, `Delete`, and `Options`. They support headers, `Params`, string/char bodies, `ContentProvider`, `ContentProviderWithoutLength`, multipart fixed items, multipart provider items, response handlers, content receivers, and progress callbacks.
- `ClientImpl::stop`, socket accessors, timeout setters, auth setters, redirect/encoding/compression toggles, proxy settings, certificate settings, hostname map, default headers, header writer, socket options, interface, CA store creation, and logger setters mutate client state used by the send pipeline.
- Under OpenSSL support, `detail::ssl_new`, `ssl_delete`, `ssl_connect_or_accept_nonblocking`, `process_server_socket_ssl`, and `process_client_socket_ssl` provide shared SSL setup, teardown, handshake waiting, and `SSLSocketStream` wrapping.
- `SSLSocketStream` implements `Stream` over an `SSL *`: readability/writability checks, timed `SSL_read`/`SSL_write` loops, endpoint lookup, socket getter, and elapsed-duration calculation.
- `SSLServer` constructors initialize server `SSL_CTX` from PEM paths, in-memory `X509`/`EVP_PKEY`, or caller-supplied setup callback. It exposes validity/context access, certificate updates, and SSL-aware socket processing.
- `SSLClient` constructors initialize client `SSL_CTX`, optional client certificates, host component cache, CA store and verify-result access, proxy CONNECT handling, cert loading, SSL initialization, SSL shutdown, SSL stream processing, and hostname verification helpers.
- The public `Client` universal wrapper parses `scheme://host:port` strings, chooses `ClientImpl` or `SSLClient`, and forwards the same verb APIs, send APIs, connection controls, settings, and SSL-specific controls to `cli_`.

## Control Flow

- `ClientImpl::process_request` writes the prepared request first. If OpenSSL is enabled and this is a direct SSL connection, it rejects a peer that appears already closed before reading the response. It then reads the status line and headers. Bodies are skipped for `204`, `HEAD`, and `CONNECT`, and also not read for `304`. For redirects with `follow_location_`, response and progress callbacks are suppressed while the body reader drains/skips as needed.
- Body reception selects either a user `content_receiver` adapter or an internal appender into `res.body`. If no receiver is installed and `Content-Length` exceeds `res.body.max_size()`, the request fails early with `Error::Read`; otherwise the body buffer is reserved before `detail::read_content` handles fixed-length, chunked, connection-close-delimited, and decompressed content.
- The multipart provider returned by `get_multipart_content_provider` is a mutable lambda. It serializes fixed `MultipartFormDataItems` only when `offset == 0`, tracks `cur_item` and `cur_start` across invocations, forwards writes through a temporary `DataSink`, treats provider `done()` as end-of-item, emits per-item endings, and eventually emits the final boundary and calls `sink.done()`.
- Most verb overloads are thin delegators. Terminal overloads create a `Request`, set `method`, `path`, `headers`, `progress`, callbacks, and optionally `start_time_` when `max_timeout_msec_ > 0`, then call `send_` or `send_with_content_provider`.
- `Post`, `Put`, and `Patch` share the content-provider path for string/char bodies, known-length providers, chunked unknown-length providers, URL-encoded params, and multipart bodies. Fixed multipart overloads serialize the full body eagerly; provider multipart overloads stream with chunked transfer through `get_multipart_content_provider`.
- `Delete` is different from the other body-capable verbs in this chunk: its terminal overload manually sets `Content-Type`, assigns `req.body`, and calls `send_` instead of routing through `send_with_content_provider`.
- `ClientImpl::stop` uses `socket_mutex_`. If requests are in flight, it only shuts down the socket and sets `socket_should_be_closed_when_request_is_done_`; otherwise it performs SSL shutdown, socket shutdown, and close itself.
- OpenSSL shared setup in `detail::ssl_new` locks around `SSL_new` and `SSL_free`, temporarily switches the socket to nonblocking mode, attaches a socket BIO, runs caller setup and connect/accept, then restores blocking mode on success or failure.
- `SSLSocketStream::read` first consumes `SSL_pending`; otherwise it waits for readability, calls `SSL_read`, and retries up to 1000 times on WANT_READ or Windows timeout-like syscall errors. `write` mirrors this with writability, size clamping to `int`, `SSL_write`, and WANT_WRITE retries.
- `SSLServer::process_and_close_socket` handshakes with `SSL_accept`, gathers remote/local endpoint strings, calls the base server request processor via `detail::process_server_socket_ssl`, then gracefully or non-gracefully frees SSL based on request-loop success before shutting down and closing the raw socket.
- `SSLClient::connect_with_proxy` sends a plain HTTP `CONNECT` over the raw socket before TLS initialization. It retries once with proxy digest auth when a 407 response contains parsable auth data, copies non-200 proxy responses into the caller response with `Error::ProxyConnection`, and closes the socket on failure.
- `SSLClient::initialize_ssl` loads CA certs once when verification is enabled, performs a nonblocking `SSL_connect`, calls an optional custom verifier, checks OpenSSL verification result, fetches the peer certificate, verifies hostnames when enabled, sets SNI, stores `socket.ssl`, or closes the socket on failure.
- `Client::Client(scheme_host_port, cert, key)` parses optional `http`/`https` scheme, bracketed IPv6 host, regular host, and port. Unsupported schemes throw unless exceptions are disabled, no scheme defaults to HTTP, `https` creates `SSLClient` only when OpenSSL support is compiled, and malformed input falls back to treating the whole string as an HTTP host on port 80.

## State

- Request-local state set in this chunk includes `Request::method`, `path`, `headers`, `progress`, `response_handler`, `content_receiver`, `body`, `start_time_`, multipart provider cursor state, and `Content-Type`/transfer headers.
- Response state written here includes `Response::version`, `status`, `reason`, `headers`, `body`, and for proxy failures the caller-visible proxy `Response`.
- `ClientImpl` mutable settings touched here include timeouts, max timeout, auth credentials, digest credentials under OpenSSL, `keep_alive_`, `follow_location_`, `url_encode_`, hostname address map, default headers, header writer, address family, TCP no-delay, IPv6-only flag, socket options, compression/decompression flags, interface, proxy endpoint and proxy auth credentials, CA paths/store, certificate and hostname verification flags, custom certificate verifier, and logger.
- Socket state is protected by `socket_mutex_` in `stop` and accessor `is_socket_open`; in-flight tracking and close deferral are established in the previous chunk but directly acted on by `stop`.
- SSL server state is `SSLServer::ctx_` plus `ctx_mutex_`; certificate updates lock the context mutex but ignore return values from `SSL_CTX_use_certificate` and `SSL_CTX_use_PrivateKey`.
- SSL client state is `SSLClient::ctx_`, `ctx_mutex_`, `initialize_cert_`, `host_components_`, and `verify_result_`. `socket.ssl` is assigned only after a successful TLS setup and cleared by `shutdown_ssl_impl`.
- Public `Client` state is the owning `std::unique_ptr<ClientImpl> cli_` plus `is_ssl_` when OpenSSL support is enabled.

## Dependencies

- Depends on earlier declarations of `ClientImpl`, `Client`, `SSLServer`, `SSLClient`, `Stream`, `SSLSocketStream`, `Request`, `Response`, `Result`, `Error`, `StatusCode`, `Headers`, `Params`, `DataSink`, content/progress callback aliases, and auth/certificate types.
- Depends heavily on earlier client send helpers: `write_request`, `send_`, `send_with_content_provider`, `handle_request`, `redirect`, `create_and_connect_socket`, `shutdown_socket`, and `close_socket`.
- Uses detail helpers from earlier chunks: header parsing/reading, response content reading/decompression, multipart serialization and boundary validation, query serialization and appending, URL encoding/decoding, `BufferStream`, `write_data`, `write_content`, `write_content_chunked`, socket select/alive helpers, endpoint lookup, `scope_exit`, `split`, `make_unique`, `random_string`, basic/bearer/digest auth header generation, and system certificate loaders.
- Uses OpenSSL APIs and macros when compiled: `SSL_CTX_new/free`, `TLS_server_method`, `TLS_client_method`, `TLS_method`, `SSL_CTX_set_options`, `SSL_CTX_set_min_proto_version`, certificate/private-key loading, `SSL_new/free`, BIO socket setup, `SSL_connect`, `SSL_accept`, `SSL_shutdown`, `SSL_read`, `SSL_write`, `SSL_get_error`, `SSL_pending`, SNI configuration, `X509_STORE`, `X509_INFO`, subjectAltName/common-name extraction, and verification constants.
- Uses platform/network APIs: `inet_pton`, `AF_INET`, `AF_INET6`, `struct in_addr`, `struct in6_addr`, Windows-specific `WSAGetLastError`/`WSAETIMEDOUT`, and conditional macOS/Windows system certificate loading.
- Public `Client` parsing depends on `std::regex`, `std::smatch`, `std::stoi`, `std::invalid_argument`, and compile-time exception/OpenSSL feature macros.

## Risks

- `ClientImpl::Get` terminal overload captures `content_receiver` by copy in a lambda without an explicit null guard. The public overloads that reach this terminal path are content-receiver overloads, so callers are expected to provide an invocable receiver; passing an empty callback would fail at invocation time.
- `process_request` reserves `res.body` only for known `Content-Length`; responses without length or with chunked transfer can still grow until `std::string::max_size()` or memory exhaustion because the payload limit passed to `detail::read_content` is `size_t::max`.
- Callback cancellation is folded into `Error::Canceled`, but later `detail::read_content` failure maps to `Error::Read` unless the lambda already set `Canceled`; edge cases in decompressor or stream errors may be hard for callers to distinguish.
- Multipart streaming state depends on provider discipline around `DataSink::done()`. A provider that writes zero bytes without calling `done()` can keep `data_available` true in downstream chunked writing logic and may cause repeated invocations without forward progress.
- `ClientImpl::stop` intentionally avoids full close while requests are in flight; callers expecting immediate resource release may only get socket shutdown plus deferred close.
- SSL context ownership is delicate. `SSLClient::set_ca_cert_store` transfers the store into `SSL_CTX` when possible and frees it if `ctx_` is null; `ClientImpl::set_ca_cert_store` only stores a pointer. Redirects can copy and reuse `ca_cert_store_`, so ownership expectations need cross-chunk confirmation.
- `SSLClient::load_certs` uses `std::call_once` while mutating local `ret`; if loading fails once, future calls do not retry because the once flag has fired.
- `SSLClient::initialize_ssl` calls `SSL_set_verify(ssl2, SSL_VERIFY_NONE, nullptr)` when verification is enabled, then performs certificate verification manually after connect. This relies on the later explicit checks staying complete and ordered before the SSL socket is accepted into `socket.ssl`.
- Hostname verification is custom and relatively permissive for wildcard matching: `*` can match a whole component and suffix `*` allows partial prefix matching inside a component. It also falls back to common name if subjectAltName matching fails, not only when SAN is absent.
- `verify_host_with_subject_alt_name` uses `ASN1_STRING_get0_data` and length-aware DNS matching, which avoids simple NUL truncation, but IP comparison checks both IPv6 and IPv4 buffers with the same `addr_len`; this is safe only because `addr_len` is set according to the detected address family.
- `SSLServer::update_certs` ignores failures from `SSL_CTX_use_certificate` and `SSL_CTX_use_PrivateKey`, so a failed hot update may leave old or inconsistent context state.
- The universal `Client` constructor has a visible `} // namespace detail` at line 9950 after the constructor body. Since this chunk starts after earlier namespace openings, this requires whole-file syntax context; as shown in this chunk it is a potential namespace/comment mismatch to verify during merge.
- When OpenSSL support is absent, a parsed `https://...` URL passes the scheme check only in the non-OpenSSL branch if scheme is not `http`, so it returns early after optional exception. With exceptions disabled, `cli_` can remain null; callers must check `is_valid()` before forwarding methods, because most forwarded methods dereference `cli_`.

## Unresolved Cross-Chunk References

- The exact declarations and default values for callback aliases, `Request`, `Response`, `Result`, `DataSink`, and `Stream` are outside this chunk and are needed to fully assess overload ambiguity and null-callback behavior.
- The send lifecycle in lines before 8134 owns socket acquisition, default header insertion, request mutex behavior, keep-alive close decisions, redirect recursion, digest auth retry, request writing, and request body provider setup. This chunk calls into and continues that lifecycle but does not fully define it.
- The detail content readers, decompressor wrappers, and write helpers are outside this range; their error handling and payload-limit semantics shape `process_request` behavior.
- Server-side non-SSL request processing and `SSLServer` base-class integration are defined in earlier chunks; this chunk only shows the SSL socket wrapper path into `process_request`.
- The ownership contract for CA stores across `ClientImpl`, `SSLClient`, `Client`, and redirects needs the declarations/destructors outside this chunk to determine whether caller-owned stores can leak, double-free, or be reused safely.
- The namespace structure around the visible `} // namespace detail` at line 9950 needs whole-file reconciliation because the nearest visible code is in `httplib` after a closed OpenSSL `detail` namespace.

