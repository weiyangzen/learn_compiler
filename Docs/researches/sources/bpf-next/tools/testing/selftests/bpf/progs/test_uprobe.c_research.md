# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_uprobe.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_uprobe.c`
- Purpose/integration: uprobe/uretprobe attachment test covering symbol versions, path-qualified specs, generic `SEC("uprobe")`, and on x86 direct `pt_regs` mutation.
- Key symbols/deps/risks: `my_pid`, result globals `test1_result..test4_result`, and x86-only `test_regs_change`/`test_regs_change_ip`. The section strings are ABI-relevant because they encode library path, symbol, and version syntax for libbpf auto-attach.
