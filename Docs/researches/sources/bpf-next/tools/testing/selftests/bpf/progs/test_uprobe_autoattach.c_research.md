# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_uprobe_autoattach.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_uprobe_autoattach.c`
- Purpose/integration: exercises libbpf uprobe auto-attach by symbol name for `/proc/self/exe` and `libc.so.6`, including argument decoding across register counts.
- Key symbols/deps/risks: result globals `uprobe_byname*`, `uretprobe_byname*`, `a[8]`, `test_pid`, and a deliberately non-autoattachable `SEC("uprobe")` program. The first probe uses `BPF_UPROBE` typed arguments plus `PT_REGS_PARM1_CORE(ctx)`; attach semantics live in the section strings.
