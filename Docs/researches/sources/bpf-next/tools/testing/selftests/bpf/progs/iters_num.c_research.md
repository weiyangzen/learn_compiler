# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iters_num.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_num.c`
Purpose: functional correctness checks for numeric iterators and `bpf_for`. It stores results into globals next to expected constants for empty ranges, negative/positive ranges, extreme `INT_MIN/INT_MAX` endpoints, invalid range errors, `BPF_MAX_LOOPS` bounds, and element-count behavior when overfetching or initializing invalid iterators. Integration role: user space can compare `res_*` against `exp_*` without parsing logs.
