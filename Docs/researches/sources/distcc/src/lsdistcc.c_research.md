# Research: sources/distcc/src/lsdistcc.c

## Purpose
- Implements `lsdistcc`, a server-discovery tool that probes candidate hostnames and optionally validates them by speaking enough of the distcc protocol to confirm service availability.

## Important APIs/Data Structures
- Central types are `enum status_e` for per-host probe state and `struct state_s` for poll-loop state, sockets, buffers, timestamps, and result flags.
- Key functions include `generate_query`, `server_read_packet_header`, `server_handle_event`, `one_poll_loop`, `detect_distcc_servers`, and `main`.
- Uses miniLZO to build a compressed test request payload.

## Control Flow
- `main` parses CLI options, builds the probe query, and launches discovery.
- `detect_distcc_servers` sets up DNS-slave infrastructure, resource limits, timers, and the overall polling loop.
- `one_poll_loop` multiplexes DNS lookups and socket progress with `poll`, dispatching per-host state machines.
- `server_handle_event` advances a host from lookup to connect to request/response validation, and `server_read_packet_header` parses protocol headers.

## Dependencies
- Depends on `netutil.h`, unlisted `clinet.h`/`rslave.h`, and bundled `minilzo`.
- Uses DNS, sockets, `poll`, alarms, resource limits, and raw distcc packet expectations.

## Integration Points
- This is an external discovery utility rather than part of the core compile path, but it reuses distcc networking assumptions and protocol framing.
- Can feed users or scripts with candidate host lists for `DISTCC_HOSTS`.

## Risks
- Stateful asynchronous probing is inherently complex and sensitive to network timing.
- DNS assumptions baked into hostname generation may not fit all deployments.
- The protocol-validation logic must track actual distcc server behavior or it will produce false negatives.

## Test/Build Signals
- Large standalone program with multiple external dependencies and timing behavior.
- Best validated with integration tests or controlled network fixtures rather than unit tests alone.
