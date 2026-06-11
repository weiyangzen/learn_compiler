# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/setsockopt-closed.c

Source group: `group-004655-6b62a63de3f6`
Grouped report: `Docs/researches/groups/group-004655-6b62a63de3f6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/setsockopt-closed.c`
- Purpose: exhaustive negative/edge-case coverage for TCP-AO `setsockopt()`/`getsockopt()` behavior on closed or unconnected sockets, including structure sizing, validation, duplicate detection, filters, and optmem limits.
- Important symbols/config: `FILTER_TEST_NKEYS = 16`; `prepare_defs()` builds per-command default sockets and structs for `TCP_AO_ADD_KEY`, `TCP_AO_DEL_KEY`, `TCP_AO_INFO`, and `TCP_AO_GET_KEYS`; `__setsockopt_checked()` centralizes expected errno checking and post-success verification.
- Coverage areas: `extend_tests()` checks undersized/oversized buffers and null pointers; `test_einval_*()` enumerates invalid fields, flags, prefixes, VRF handling, listen-socket restrictions, and unsupported combinations; `duplicate_tests()` exercises key identity collisions.
- Filter testing: `prepare_test_keys()` installs many keys with varying `sndid`/`rcvid`/addr/current/rnext properties; `filter_tests()` validates `TCP_AO_GET_KEYS` filtering by address, IDs, `is_current`, `is_rnext`, and `nkeys` truncation semantics.
- Integration/dependencies: uses many `aolib` helpers (`test_prepare_def_key`, `test_verify_socket_key`, `test_set_md5`, `test_get_optmem`, etc.) and kernel ABI constants like `TCP_AO_KEYF_IFINDEX` and `KERNEL_TCP_AO_KEY_SZ_ROUND_UP`.
- Risks/study notes: this file is effectively ABI conformance documentation; several assertions depend on kernel-side normalization and on global `optmem_max`, so environment drift or concurrent tests can change outcomes.
