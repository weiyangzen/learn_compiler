# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_listen.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sockmap_listen.c`
- Purpose: exhaustive selftest driver for listener support in `BPF_MAP_TYPE_SOCKMAP`/`SOCKHASH`, covering map CRUD semantics, child socket cloning, redirect helpers, and reuseport selection across IPv4/IPv6 and TCP/UDP.
- Important symbols: `test_ops()/test_redir()/test_reuseport()` build subtest matrices; `serial_test_sockmap_listen()` toggles `skel->bss->test_sockmap` to reuse one BPF object for sockmap vs sockhash; helper clusters like `test_insert_*`, `test_accept_*`, `test_reuseport_*` each target a kernel edge case.
- Dependencies: heavy use of `sockmap_helpers.h` wrappers (`socket_loopback`, `create_socket_pairs`, `add_to_sockmap`, `recv_timeout`), libbpf map/program attach APIs, pthreads for race tests, and generated skeleton `test_sockmap_listen.skel.h`.
- Integration role: userspace orchestrator for BPF programs/maps defined in the paired skeleton; it validates expected errno behavior and listener callback restoration after attach/detach and map deletion.
- Risks/study notes: many assertions depend on kernel timing and implementation-specific errno differences (`EINVAL` vs `ENOENT`); attach/detach cleanup is manual and partial early returns can skip later matrix coverage; reuseport tests rely on helper/BPF interaction rather than packet inspection alone.
