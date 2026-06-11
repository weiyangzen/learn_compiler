# Research: sources/bpf-next/samples/kprobes/kprobe_example.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/kprobes/kprobe_example.c`
- Purpose: sample module showing a plain `kprobe` on a named function, defaulting to `kernel_clone`.
- Key symbols: module param `symbol`; static `struct kprobe kp`; `handler_pre()` and `handler_post()` print architecture-specific register state before/after the probed instruction.
- Dependencies/integration: uses `register_kprobe()`/`unregister_kprobe()` and per-arch `pt_regs` layouts.
- Risks/study notes: the sample is architecture-conditional and only prints fields present on each supported arch; good for studying how `pt_regs` naming varies across architectures.
