# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_vmlinux.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_vmlinux.c`
- Purpose/integration: validates that `vmlinux.h`-based type info works across tracepoint, raw tracepoint, tp_btf, kprobe, and fentry attachment styles.
- Key symbols/deps/risks: booleans `tp_called`, `raw_tp_called`, `tp_btf_called`, `kprobe_called`, `fentry_called`, and constant `MY_TV_NSEC`. All programs key off a `nanosleep` argument field value, so this is a cross-attach CO-RE/access smoke test.
