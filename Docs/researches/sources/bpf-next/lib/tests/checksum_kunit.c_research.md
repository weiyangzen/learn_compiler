# Research: sources/bpf-next/lib/tests/checksum_kunit.c

Source group: `group-003985-dd3ddbb1e1b3`
Grouped report: `Docs/researches/groups/group-003985-dd3ddbb1e1b3_research.md`

## `sources/bpf-next/lib/tests/checksum_kunit.c`
- Purpose: KUnit verification for checksum primitives: `csum_partial`, `csum_fold`, `ip_fast_csum`, and `csum_ipv6_magic`.
- Important symbols/config: large precomputed tables (`expected_results`, `init_sums_no_overflow`, `expected_csum_ipv6_magic`, `expected_fast_csum`) are the oracle. Helpers `to_sum16()` and `to_wsum()` normalize endian handling.
- Dependencies: `<asm/checksum.h>`, `<net/ip6_checksum.h>`, KUnit, and `CONFIG_NET` for the IPv6 magic test.
- Integration role: stresses checksum logic across many lengths, alignments, all-carry/no-carry scenarios, IPv4 header words, and IPv6 pseudo-header inputs.
- Risks: table-driven expectations are architecture-endian sensitive by design; if the tables are wrong, the tests become misleading; large constant blobs make maintenance harder.
- Study notes: `assert_setup_correct()` is the sanity anchor; the three `test_csum_*inputs()` cases clearly separate randomized regression data from carry-behavior reasoning.
