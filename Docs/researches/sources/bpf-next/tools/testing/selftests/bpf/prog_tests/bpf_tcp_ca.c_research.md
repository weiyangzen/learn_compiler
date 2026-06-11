# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_tcp_ca.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_tcp_ca.c`
- Purpose: comprehensive struct_ops TCP congestion-control test suite covering custom algorithms, autoattach, fallback behavior, link update/replace, unsupported ops, and kfunc eligibility.
- Important symbols: `test_dctcp()`, `test_cubic()`, `test_dctcp_autoattach_map()`, `test_invalid_license()`, `test_dctcp_fallback()`, `test_update_ca()`, `test_link_replace()`, `test_tcp_ca_kfunc()`.
- Dependencies/config: many skeletons (`bpf_dctcp`, `bpf_cubic`, `tcp_ca_update`, `bpf_cc_cubic`, negative cases), network helpers for loopback TCP sessions, and libbpf print-hook interception for verifier/log matching.
- Integration role: validates both steady-state packet flow under BPF congestion control and control-plane operations like struct_ops map attach, map update through link replacement, and selective autoattach for maps.
- Risks/study notes: combines runtime socket behavior with loader diagnostics, so failures can come from verifier policy, struct_ops ABI, or actual congestion-control execution. The fallback and update tests are especially valuable for studying link/map rebinding semantics.
