# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/ip_check_defrag.c

Source group: `group-004592-646af1835029`
Grouped report: `Docs/researches/groups/group-004592-646af1835029_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/ip_check_defrag.c`
Purpose: netfilter-path fragment rejection test for IPv4 and IPv6 using dynptr packet access. Important symbols are `shootdowns`, helpers `is_frag_v4()`, `is_frag_v6()`, handlers `handle_v4()`/`handle_v6()`, and netfilter program `defrag()`; dependencies include `bpf_dynptr_from_skb()`, dynptr slicing, and `bpf_nf_ctx`, with study notes on the deliberate simplifying assumption that IPv6 fragmentation header follows the fixed header directly.
