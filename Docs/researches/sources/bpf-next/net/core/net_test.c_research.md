# Research: sources/bpf-next/net/core/net_test.c

Source group: `group-004049-efe89965231c`
Grouped report: `Docs/researches/groups/group-004049-efe89965231c_research.md`

## `sources/bpf-next/net/core/net_test.c`
- Purpose: KUnit coverage for two net-core primitives: skb GSO segmentation behavior and IP tunnel flag bitmap compatibility helpers.
- Important symbols/config:
  - GSO test matrix: `enum gso_test_nr`, `struct gso_test_case`, `cases[]`, `gso_test_func()`.
  - Helpers construct synthetic SKBs with linear data, page frags, and `frag_list` chains; validates segment lengths, headers, and `segs->prev`.
  - Tunnel flag tests: `struct ip_tunnel_flags_test`, `ip_tunnel_flags_test[]`, `ip_tunnel_flags_test_run()` validate `ip_tunnel_flags_is_be16_compat()`, conversion to/from `__be16`.
  - Registered as `kunit_suite` named `net_core`.
- Dependencies:
  - KUnit, `linux/skbuff.h`, `net/ip_tunnels.h`, page allocator, GSO feature flags like `NETIF_F_GSO_PARTIAL`.
- Integration role: regression tests for low-level networking helpers that are hard to reason about from protocol-level tests alone.
- Risks:
  - Coverage is targeted, not exhaustive; comments note a known TODO for non-uniform frag-list with SG.
  - Test expectations encode historical bugfixes by commit reference, so behavior changes here may represent ABI-like regressions in skb semantics.
- Study notes:
  - The case table is the most useful reading surface; it documents intended segmentation behavior more clearly than `skb_segment()` internals do.
  - Tunnel-flag tests are especially about compatibility constraints when flags are serialized into legacy `__be16`.
