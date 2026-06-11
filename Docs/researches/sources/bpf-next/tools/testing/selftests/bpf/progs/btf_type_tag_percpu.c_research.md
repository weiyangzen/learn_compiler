# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/btf_type_tag_percpu.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/btf_type_tag_percpu.c`
Tests BTF type-tag handling around percpu pointers: two fentry programs reading fields from custom testmod types, plus TP-BTF programs that access `cgroup->self.rstat_cpu` directly and via `bpf_per_cpu_ptr()`. Integration role is verifying correct typing and helper usage for percpu-tagged kernel pointers.
