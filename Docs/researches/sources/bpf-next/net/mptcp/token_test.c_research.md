# Research: sources/bpf-next/net/mptcp/token_test.c

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/mptcp/token_test.c`
- Purpose: KUnit coverage for basic token lifecycle behavior on request sockets and established `mptcp_sock` instances.
- Important symbols: test builders (`build_req_sock`, `build_icsk`, `build_ctx`, `build_msk`), cases (`mptcp_token_test_req_basic`, `mptcp_token_test_msk_basic`, `mptcp_token_test_accept`, `mptcp_token_test_destroyed`), suite `mptcp_token_suite`.
- Dependencies/config: depends on KUnit, `protocol.h`, `init_net`, `tcp_prot`, and exported token helpers; also assumes enough fake object setup for token code to dereference `sk_prot`, `sk_refcnt`, and ULP context.
- Integration role: unit-tests the standalone token container logic rather than full handshake/subflow behavior.
- Risks: coverage is narrow; it does not exercise hash collisions, namespace filtering beyond `init_net`, iteration, or concurrent lookup/removal behavior. `build_icsk()` plus passing `(struct sock *)icsk` relies on structure layout assumptions visible in test intent but not validated here.
- Study notes: good reference for minimum fields token helpers need initialized on fake sockets and request socks.
