# Research: sources/bpf-next/arch/riscv/kernel/probes/Makefile

Source group: `group-000858-9abff3e8fb08`
Grouped report: `Docs/researches/groups/group-000858-9abff3e8fb08_research.md`

## `sources/bpf-next/arch/riscv/kernel/probes/Makefile`
- Purpose: builds kprobes/uprobes/rethook objects and strips ftrace instrumentation from sensitive probe files.
- Important symbols/config: object lists for `CONFIG_KPROBES`, `CONFIG_UPROBES`, `CONFIG_RETHOOK`, `CFLAGS_REMOVE_*`.
- Dependencies: probe subsystem configs.
- Integration role: wires the RISC-V probes implementation into the kernel build.
- Risks: files involved in probing/trampolines must avoid self-instrumentation; hence explicit `CC_FLAGS_FTRACE` removal.
- Study notes: `decode-insn.o` and `simulate-insn.o` are shared by kprobes and uprobes.
