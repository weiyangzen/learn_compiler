# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_hash_map.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_hash_map.c`
Hash-map iterator with dual modes: a selftest mode that updates/deletes entries and collects sums, and a pretty-print mode matching bpftool-like output; also includes a sleepable dummy iterator. Integration role is validating hash-map iteration semantics, size checks, and RCU access to deleted values.
