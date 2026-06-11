# Research: sources/bpf-next/net/ipv4/syncookies.c

Source group: `group-004069-3b67584f6a81`
Grouped report: `Docs/researches/groups/group-004069-3b67584f6a81_research.md`

## `sources/bpf-next/net/ipv4/syncookies.c`

Purpose: IPv4 TCP SYN cookie generation, validation, timestamp option encoding/decoding, and reconstruction of a `request_sock`/child socket from a validated ACK when the SYN backlog overflow path is active.

Important symbols/configuration: `syncookie_secret[2]` seeds `cookie_hash()`. Cookie layout uses `COOKIEBITS`/`COOKIEMASK`, with upper bits carrying time and low bits carrying encoded MSS bucket data. Timestamp option packing uses `TS_OPT_WSCALE_MASK`, `TS_OPT_SACK`, `TS_OPT_ECN`, `TSBITS`, and `cookie_init_timestamp()`/`cookie_timestamp_decode()`. Cookie encode/decode entry points are `__cookie_v4_init_sequence()`, `cookie_v4_init_sequence()`, `__cookie_v4_check()`, and `cookie_v4_check()`. `msstab[]` is the hardcoded MSS bucket table. Request reconstruction flows through `cookie_tcp_reqsk_init()`, `cookie_tcp_reqsk_alloc()`, `cookie_tcp_check()`, `tcp_get_cookie_sock()`. Optional branches exist for BPF (`cookie_bpf_check()`), MPTCP, SMC, and TCP-AO.

Dependencies/integration: uses secure sequence helpers from `secure_seq`, TCP option parsing/state (`tcp_parse_options`, `tcp_select_initial_window`, `tcp_request_sock`), routing (`ip_route_output_key`) to recover window metrics, listener accept path (`syn_recv_sock`, reqsk queues), and netns sysctls such as `sysctl_tcp_syncookies`, `sysctl_tcp_timestamps`, `sysctl_tcp_sack`, `sysctl_tcp_window_scaling`. It sits directly on the SYN flood mitigation path between TCP listen backlog overflow handling and normal child-socket creation.

Risks: syncookies necessarily discard original SYN state, so recovery depends on re-parsing the ACK and on encoded timestamp bits; unsupported or disabled options cause fallback/failure. MSS fidelity is coarse because only bucket indices from `msstab[]` are encoded. Correctness is sensitive to sequence/timestamp secret consistency and current sysctl settings at validation time. Rebuilding the route to re-derive window parameters is a pragmatic approximation and may diverge from conditions at original SYN receipt.

Study notes: the minimal path is `__cookie_v4_init_sequence()` for transmit-side cookie creation, then `cookie_v4_check()` for receive-side validation and child reconstruction. Pay attention to how timestamp echo is used as an auxiliary option channel and how `req->syncookie` / BPF paths alter normal window-scale handling.
