# Research: sources/bpf-next/tools/testing/selftests/sched_ext/enq_select_cpu.bpf.c

Source group: `group-004666-2d76afdbae23`
Grouped report: `Docs/researches/groups/group-004666-2d76afdbae23_research.md`

## `sources/bpf-next/tools/testing/selftests/sched_ext/enq_select_cpu.bpf.c`
Purpose: validates `scx_bpf_select_cpu_dfl()` from both `ops.enqueue()` and a syscall BPF program. Key symbols: trivial `select_cpu` that bounces to enqueue, enqueue choosing local/global based on `found`, syscall prog `select_cpu_from_user`, UEI recording. Dependencies/integration: couples scheduler path and `bpf_prog_test_run_opts` path around the same CPU-picking helper. Study note: useful for checking helper availability across SCX and syscall program contexts.
