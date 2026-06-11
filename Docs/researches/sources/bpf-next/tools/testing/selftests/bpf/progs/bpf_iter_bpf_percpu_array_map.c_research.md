# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_percpu_array_map.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_percpu_array_map.c`
Per-CPU array-map iterator that sums keys and per-CPU values by manual stride (`step = 8`) for `num_cpus`. Integration role is verifying percpu map-element layout exposed to iterators; risk/study note is the hard-coded slot stride assumption.
