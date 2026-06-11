# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/map_percpu_stats.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/map_percpu_stats.c`
Purpose: seq iterator over BPF maps that prints the aggregated element count for a chosen `target_id`. It depends on ksym `bpf_map_sum_elem_count()` and `iter/bpf_map`. Study note: compact example of combining BPF iterators with seq output and a kernel ksym.
