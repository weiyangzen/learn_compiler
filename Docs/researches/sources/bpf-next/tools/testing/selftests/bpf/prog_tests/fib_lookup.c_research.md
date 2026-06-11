# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fib_lookup.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/fib_lookup.c`
- Purpose: exercises `bpf_fib_lookup` across IPv4/IPv6 neighbor states, direct-table lookups, source-address derivation, and mark-based policy routing. It sets up a custom netns topology and routing state, writes lookup parameters into BSS, test-runs one program per case, and checks return code, selected addresses, MAC, and post-lookup `tbid` zeroing.
- Dependencies/integration: uses `fib_lookup.skel.h`, `network_helpers.h`, many `ip`/sysctl setup calls, and `struct bpf_fib_lookup` passed through BSS. Risks/study notes: environment construction is complex but readable; this file is a strong study artifact for exact helper-flag semantics like `BPF_FIB_LOOKUP_SKIP_NEIGH`, `SRC`, `MARK`, `DIRECT`, and `TBID`.
