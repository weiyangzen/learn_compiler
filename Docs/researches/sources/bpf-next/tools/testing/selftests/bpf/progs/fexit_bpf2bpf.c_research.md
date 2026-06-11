# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/fexit_bpf2bpf.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/fexit_bpf2bpf.c`
Purpose: fexit and freplace coverage for BPF-to-BPF subprogs, including packet access, return-value capture, conservative arg typing after optimization, and packet write access in replacements. Important symbols are multiple result globals, `test_main`, `test_subprog1/2/3`, freplace programs `new_get_skb_len`, `new_get_skb_ifindex`, `new_get_constant`, `new_test_pkt_write_access_subprog`; dependencies include direct packet access and `__builtin_preserve_access_index`, and risks are optimizer-dependent subprog signatures and randomized upper-32-bit return handling.
