# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/get_func_ip_test.c

Source group: `group-004582-7f4687122bb5`
Grouped report: `Docs/researches/groups/group-004582-7f4687122bb5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/get_func_ip_test.c`
Purpose: validates function IP capture for entry probes, body probes, uprobes, and function-session variants. Key symbols are local triggers `uprobe_trigger()` / `uprobe_trigger_body()`, architecture-gated body tests on `__x86_64__`, and use of `CONFIG_X86_KERNEL_IBT` to choose body kprobe offset. Dependencies: three skeletons, inline assembly symbol export for `uprobe_trigger_body`, and libbpf attach APIs. Risks/study notes: body probes are highly arch-specific and offset-sensitive; entry tests mix kprobe/fentry/uprobe coverage in one skeleton.
