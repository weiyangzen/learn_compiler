# Research: sources/bpf-next/net/mptcp/Kconfig

Source group: `group-004100-357bc068870d`
Grouped report: `Docs/researches/groups/group-004100-357bc068870d_research.md`

## `sources/bpf-next/net/mptcp/Kconfig`
- Purpose: Kconfig entry point for Multipath TCP feature selection and related subfeatures/tests.
- Important symbols/config: `CONFIG_MPTCP` depends on `INET` and selects `SKB_EXTENSIONS`, `CRYPTO_LIB_SHA256`, and `CRYPTO_LIB_UTILS`; `CONFIG_MPTCP_IPV6` requires built-in IPv6; `CONFIG_INET_MPTCP_DIAG` follows `INET_DIAG`; `CONFIG_MPTCP_KUNIT_TEST` builds crypto/token KUnit tests.
- Integration role: gates the whole `net/mptcp` subtree and its optional observability/test features.
- Risks/study notes: `MPTCP_IPV6` is `bool` with `depends on IPV6=y`, so no modular IPv6 support path here; KUnit text documents tests as dev-only, not production.
