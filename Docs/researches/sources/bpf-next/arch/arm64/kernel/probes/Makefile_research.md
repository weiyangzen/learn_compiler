# Research: sources/bpf-next/arch/arm64/kernel/probes/Makefile

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/probes/Makefile`
Purpose: build wiring for arm64 kprobes/uprobes objects. Important configuration: `CONFIG_KPROBES` builds `kprobes.o`, `decode-insn.o`, `kprobes_trampoline.o`, `simulate-insn.o`; `CONFIG_UPROBES` reuses `decode-insn.o` and `simulate-insn.o` with `uprobes.o`. Integration: shows the decode/simulate layer is shared between kernel and user probes. Study note: object reuse explains why instruction classification is split from probe-specific control flow.
