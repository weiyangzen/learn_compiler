## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is part of a libabigail ABI corpus XML file for `test-diff-suppr`, representing a “new” ABI snapshot for PR25128. The visible data is not executable code; it is serialized ABI metadata extracted from an Android common-mainline Linux kernel build, mostly IPv4/TCP networking translation units.

Important configuration and format details:
- ABI format is XML with repeated `<abi-instr>` units.
- Each instruction records `version='1.0'`, `address-size='64'`, source `path`, and `language='LANG_C89'`.
- Declarations use stable internal references like `type-id-3558`, `type-id-12984`, etc.
- Function entries include source location, ELF symbol identity, binding, visibility, and parameter/return type IDs.
- Struct/class entries include exact `size-in-bits`, member offsets, source file paths, and declaration IDs.

Visible ABI coverage includes kernel networking files:
- `net/ipv4/ip_sockglue.c`: socket option entry points such as `ip_setsockopt`, `compat_ip_setsockopt`, `ip_getsockopt`, and `compat_ip_getsockopt`.
- `net/ipv4/inet_hashtables.c`: bind/listen/established socket hash helpers including `inet_put_port`, `__inet_lookup_listener`, `__inet_lookup_established`, `inet_hash`, `inet_unhash`, and hashinfo initialization/allocation helpers.
- `net/ipv4/inet_timewait_sock.c`: `inet_timewait_sock` and `inet_bind_bucket` layouts plus timewait lifecycle functions like `inet_twsk_alloc`, `inet_twsk_hashdance`, `inet_twsk_deschedule_put`, and `inet_twsk_purge`.
- `net/ipv4/inet_connection_sock.c`: connection socket operations for port allocation, accept, timers, routing, request queues, child sockets, listen lifecycle, sockopts, and PMTU update.
- `net/ipv4/tcp.c`: large TCP public ABI surface, including `struct tcp_info`, TCP memory accounting globals, send/receive paths, socket options, state transitions, shutdown/close/disconnect, and `tcp_get_info`.
- `net/ipv4/tcp_input.c`: TCP option structs, request-socket callback types, SYNACK enum, receive-state functions, option parsing, syncookie MSS, and connection request handling.
- `net/ipv4/tcp_output.c`: initial window selection, MSS/MTU helpers, SYNACK construction, connect, ACK send, and SYNACK retransmission.
- `net/ipv4/tcp_ipv4.c`: IPv4 TCP ops structures and globals such as `ipv4_specific`, `tcp_prot`, `tcp_hashinfo`, plus connect, receive, filtering, proc-seq iteration, and destroy helpers.
- `net/ipv4/tcp_minisocks.c`: TIME_WAIT/request child handling with `enum tcp_tw_status`.
- `net/ipv4/tcp_cong.c`: congestion-control registration and Reno helpers, with extensive visible TCP socket layout dependencies.
- Smaller units: `tcp_fastopen.c`, `tcp_rate.c`, `tcp_ulp.c`, `tcp_offload.c`, and `datagram.c`.

Key ABI-sensitive symbols and layouts:
- UAPI/layout-sensitive structs include `tcp_info`, `inet_timewait_sock`, `inet_bind_bucket`, `tcp_options_received`, `tcp_fastopen_cookie`, `tcp_request_sock_ops`, `inet_connection_sock_af_ops`, `tcp_sock`, `inet_connection_sock`, `inet_sock`, and IPv6 support structs pulled in through dependencies.
- Several structs contain bitfields with low bit offsets, making compiler/debug-info interpretation important.
- Function pointer tables are represented through explicit `function-type` nodes and pointer typedefs, especially for TCP request ops, AF ops, ULP ops, congestion-control hooks, and sync MSS callbacks.
- Exported/global variables visible include `tcp_rx_skb_cache_key`, `tcp_tx_delay_enabled`, `tcp_orphan_count`, `sysctl_tcp_mem`, `tcp_memory_allocated`, `tcp_sockets_allocated`, `tcp_memory_pressure`, `ipv4_specific`, `tcp_prot`, `tcp_hashinfo`, and `raw_v4_hashinfo` beginning at the chunk end.

Dependencies and integration role:
- This file is test fixture data consumed by libabigail diff/suppression tests, not by the kernel itself.
- The XML encodes cross-translation-unit dependencies through `type-id` references and source paths under `/ws/android/kernel/aosp/common-mainline/common/...`.
- It likely acts as the “new” side of an ABI comparison pair, where libabigail validates expected differences or suppressions for PR25128.
- The fixture stresses ABI comparison across kernel-internal structs, UAPI structs, exported globals, function declarations, function pointer tables, typedefs, arrays, enums, and unions.

Risks:
- Manual edits are high risk because `type-id` references must remain internally consistent.
- Struct offsets and sizes are ABI-critical; even small changes to bitfield offsets, padding, or member ordering can alter expected test results.
- The visible chunk is partial and starts/ends mid-document, so conclusions about the full fixture, suppressions, expected diagnostics, or paired “old” XML cannot be made from this view alone.
- Absolute build paths are embedded in the fixture; tests may depend on exact path text if matching rules include paths.

Study notes:
- Treat this as generated ABI metadata, not hand-authored source.
- When studying failures around this fixture, map reported symbols back to `<function-decl>`, `<var-decl>`, or `<class-decl>` entries by `elf-symbol-id`, `name`, and `type-id`.
- For layout regressions, compare `size-in-bits` and each `layout-offset-in-bits`.
- For API signature regressions, compare parameter order, parameter `type-id`s, and return `type-id`.
- For function table changes, inspect both the struct member type and the referenced `<function-type>` declaration.
