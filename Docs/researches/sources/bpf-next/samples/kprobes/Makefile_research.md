# Research: sources/bpf-next/samples/kprobes/Makefile

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/kprobes/Makefile`
- Purpose: builds entry and return kprobe samples.
- Key config: `CONFIG_SAMPLE_KPROBES` selects `kprobe_example.o`; `CONFIG_SAMPLE_KRETPROBES` selects `kretprobe_example.o`.
- Integration: samples pair with the tracing docs noted in comments.
