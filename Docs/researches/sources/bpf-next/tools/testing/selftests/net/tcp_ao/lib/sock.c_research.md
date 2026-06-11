# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/sock.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/lib/sock.c`
- Purpose: socket-side helpers for TCP-AO/TCP-MD5 tests: listen/connect setup, polling, AO key/info getsockopt/setsockopt helpers, counter collection, and echo-style client/server traffic loops.
- Important symbols: `test_server_port = 7010`; `__test_listen_socket()` binds to `veth_name`, sets nonblocking mode, and listens; `__test_connect_socket()` supports async or blocking connect completion via `select()`/`SO_ERROR`.
- AO/MD5 ABI coverage: `__test_set_md5()` fills `struct tcp_md5sig` for `TCP_MD5SIG_EXT`; `test_prepare_key_sockaddr()` prepares `struct tcp_ao_add`; `test_get_one_ao()`, `test_get_ao_info()`, `test_set_ao_info()` exercise `TCP_AO_GET_KEYS` and `TCP_AO_INFO`.
- Counter integration: `test_get_tcp_counters()` merges per-netns `netstat_*` counters with per-socket/per-key AO stats from getsockopt; `test_cmp_counters()` and `test_assert_counters_*()` validate monotonicity and expected deltas.
- Traffic helpers: `_test_server_run()` is an echo loop gated by `__test_skpair_poll()`; `test_client_loop()` sends randomized chunks, receives echoed bytes, and verifies payload integrity.
- Risks/study notes: polling logic depends on synchronized peers and sideband error propagation through shared `volatile int *err`; `test_cmp_getsockopt_setsockopt()` encodes kernel-specific normalization for `"cmac(aes128)"` vs `"cmac(aes)"` and default MAC length 12, which is critical when interpreting failures.
