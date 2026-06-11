# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/lpm_trie.h

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/lpm_trie.h`
Purpose: shared benchmark ABI for LPM trie tests. It defines `struct trie_key`, the benchmark operation enum, and the special return codes `LPM_BENCH_SUCCESS` and `LPM_BENCH_REINIT_MAP`. Integration role: user space and BPF code share these constants.
