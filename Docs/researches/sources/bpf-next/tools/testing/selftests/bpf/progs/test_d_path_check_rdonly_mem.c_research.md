# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_d_path_check_rdonly_mem.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_d_path_check_rdonly_mem.c`
Negative verifier test for `bpf_d_path()` writing into read-only memory obtained from `bpf_per_cpu_ptr(&bpf_prog_active, cpu)`. The core symbols are `bpf_prog_active __ksym`, `bpf_per_cpu_ptr()`, and the illegal helper call. Its role is type/region enforcement for helper output buffers; the study note is that the failure is about writable memory classification, not pointer nullability.
