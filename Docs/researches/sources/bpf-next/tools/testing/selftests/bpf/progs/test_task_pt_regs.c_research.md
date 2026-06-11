# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_task_pt_regs.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_task_pt_regs.c`
- Purpose/integration: uprobe test comparing `bpf_task_pt_regs(current)` with the actual uprobe `ctx`.
- Key symbols/deps/risks: raw byte arrays `current_regs` and `ctx_regs` sized to `sizeof(struct pt_regs)`, plus `uprobe_res`. Uses `bpf_probe_read_kernel()` because full `pt_regs` layout is not exported through BTF/userspace headers.
