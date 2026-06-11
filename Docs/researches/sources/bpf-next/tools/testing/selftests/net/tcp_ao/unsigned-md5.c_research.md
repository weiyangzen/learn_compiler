# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/unsigned-md5.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/unsigned-md5.c`
- Purpose: matrix test for interactions among unsigned TCP, TCP-MD5, and TCP-AO, including mixed server/client policy, counter effects, refusal modes, pre/post installation restrictions, and VRF/l3index cases.
- Important symbols/config: shared passwords `md5_password` and `ao_password`; `sk_pair` is a cross-thread error channel; `setup_vrfs()` creates `"ksft-vrf"` with ifindex `200` and table `42` when `CONFIG_NET_VRF` exists.
- Server side: `try_accept()` configures listen sockets with optional MD5/AO/AO_REQUIRED, waits via `test_skpair_wait_poll()`, then validates accept success or timeout/key-reject plus netstat/per-socket counters.
- Client side: `try_connect()` configures outbound sockets, optionally binds specific source addresses, and validates `connect()` success, timeout, refusal, or `EKEYREJECTED`; `open_add()`/`try_to_add()`/`try_to_preadd()` exercise restrictions on mixing MD5 and AO keys before and after connection establishment.
- VRF/l3index focus: `client_vrf_tests()` encodes a large compatibility matrix for MD5 and AO keys with no l3index, l3index `0`, and l3index `N`; comments describe expected rejection/allow rules.
- Risks/study notes: this is a dense policy test rather than a traffic test; interpretation hinges on the exact address chosen (`this_ip_addr`, `client2`, `client3`) and whether failure is expected from peer policy, local `setsockopt()`, or connect-time handshake outcome.
