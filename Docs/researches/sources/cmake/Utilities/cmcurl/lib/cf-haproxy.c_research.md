# Research: sources/cmake/Utilities/cmcurl/lib/cf-haproxy.c

## Purpose
This file implements a connection filter that prepends an HAProxy PROXY protocol line to a freshly connected upstream socket, allowing curl to present synthetic client/source addressing information to a cooperating upstream proxy or server.

## Important APIs/Data Structures
- `struct cf_haproxy_ctx` stores the small state machine and outbound header buffer.
- `Curl_cft_haproxy` is the registered filter type.
- `Curl_cf_haproxy_insert_after` is the insertion API.
- Main helpers are `cf_haproxy_date_out_set`, `cf_haproxy_connect`, `cf_haproxy_adjust_pollset`, and simple reset/free routines.

## Control Flow
After the lower filter finishes connecting, `cf_haproxy_connect` builds the outgoing PROXY line on first entry, transitions from `HAPROXY_INIT` to `HAPROXY_SEND`, and sends buffered bytes incrementally through the next filter until the line is fully written. The header content is either `PROXY UNKNOWN\r\n` for Unix sockets or a `PROXY TCP4/TCP6 ...` line built from actual connection IP/port data, optionally overridden by `STRING_HAPROXY_CLIENT_IP`. Once all bytes are sent, the filter marks itself connected and frees the transient output buffer.

## Dependencies
- Uses connection-filter infrastructure, dynamic buffers, address inspection via `Curl_conn_cf_get_ip_info`, and curl connection metadata from `urldata.h`.
- Unix-socket behavior is feature-gated by `USE_UNIX_SOCKETS`.

## Integration Points
- Inserts as a setup/proxy filter above an already connected lower transport.
- Reads optional user configuration through `data->set.str[STRING_HAPROXY_CLIENT_IP]`.
- Adjusts poll interest so the multi loop knows the filter is waiting to write its PROXY header after the lower connection is ready.

## Risks
- The function name `cf_haproxy_date_out_set` appears to be a typo for `data_out`; harmless at runtime but a maintainability signal.
- Incorrect local/remote IP information from lower filters would generate a misleading PROXY line.
- Once sent, the PROXY line is irreversible protocol bytes at the start of the stream; misconfiguration will break the session immediately.

## Test/Build Signals
- Very small explicit state machine and `CF_TYPE_PROXY | CF_TYPE_SETUP` classification show this filter is expected to be deterministic and front-loaded during connection establishment.
- Separate handling for Unix sockets vs TCP4/TCP6 indicates protocol-format tests should cover both path families.
