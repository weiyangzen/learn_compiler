# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe_autoattach.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/uprobe_autoattach.c`
- Purpose: validates skeleton auto-attach for uprobes/uretprobes on both local functions and shared-library symbols.
- Important symbols: `autoattach_trigger_func()`, `test_uprobe_autoattach()`, BSS fields `uprobe_byname_*`, `uretprobe_byname_*`, and captured argument array `a[]`.
- Dependencies: `test_uprobe_autoattach.skel.h`, libc `fopen("/dev/null")`.
- Integration role: regression for libbpf auto-attach metadata and argument capture conventions across register-argument counts.
- Risks: some assertions are ABI-dependent and therefore guarded by `FUNC_REG_ARG_CNT`.
- Study notes: one function call triggers both the local-function probes and the shared-library probes via `fopen()`.
