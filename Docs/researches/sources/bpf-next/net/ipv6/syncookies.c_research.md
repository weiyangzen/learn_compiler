# Research: sources/bpf-next/net/ipv6/syncookies.c

Source group: `group-004083-b3e0085522be`
Grouped report: `Docs/researches/groups/group-004083-b3e0085522be_research.md`

## `sources/bpf-next/net/ipv6/syncookies.c`
- Purpose: IPv6 TCP syncookie generation, validation, and post-validation request socket reconstruction.
- Important symbols: `syncookie6_secret[2]` holds siphash keys; `msstab[]` is the IPv6-specific MSS bucket table; `secure_tcp_syn_cookie()` and `check_tcp_syn_cookie()` encode/decode cookies with time and MSS index packed into the sequence space.
- Dependencies: relies on siphash/random init, `tcp_cookie_time()`, generic TCP option parsing, timestamp-cookie helpers, `cookie_tcp_reqsk_alloc()`, and IPv6 route lookup via `ip6_dst_lookup_flow()` during ACK validation.
- Integration role: `__cookie_v6_init_sequence()` exports cookie sequence creation for SYN-ACK generation; `cookie_v6_check()` reconstructs a `request_sock`/child socket path for ACKs arriving under syncookie mode.
- Risks: only an MSS index is preserved, so option/state reconstruction is intentionally lossy; validation depends on cookie age window and timestamp decoding; failure paths increment syncookie stats and often collapse to `-EINVAL`/drop.
- Study notes: the file is compact. Read `__cookie_v6_init_sequence()`, `__cookie_v6_check()`, then `cookie_v6_check()` to see the full lifecycle from SYN cookie emission to ACK admission.
