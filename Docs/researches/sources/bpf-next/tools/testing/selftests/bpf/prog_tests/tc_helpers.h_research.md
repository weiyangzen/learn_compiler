# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_helpers.h

Source group: `group-004587-11f473f662c2`
Grouped report: `Docs/researches/groups/group-004587-11f473f662c2_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/tc_helpers.h`
- Purpose: shared helpers for TC/TCX selftests.
- Important symbols: `ifindex_from_link_fd()` reads `bpf_link_info.tcx.ifindex`; `__assert_mprog_count()` wraps `bpf_prog_query`; `assert_mprog_count[_ifindex]()` target loopback or explicit ifindex; `tc_skel_reset_all_seen()` zeros BSS flags in `struct test_tc_link`.
- Dependencies: `test_progs.h`, `bpf_link_get_info_by_fd`, `bpf_prog_query`; assumes `struct test_tc_link` layout from `test_tc_link.skel.h`.
- Integration role: centralizes chain-count assertions and BSS reset behavior used heavily by `tc_links.c`, `tc_opts.c`, and `tc_netkit.c`.
- Risks: `loopback` defaults to `1`; `tc_skel_reset_all_seen()` is tightly coupled to one skeleton type and would not generalize without matching BSS layout.
- Study notes: the `bpf_prog_query()` count checks are the main abstraction these tests use to verify attach/detach ordering without parsing `tc` output.
