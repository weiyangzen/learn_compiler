# Research: sources/bpf-next/arch/csky/kernel/probes/Makefile

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/probes/Makefile`
Build rules for probe support. Kprobes and uprobes share `decode-insn.o` and `simulate-insn.o`; trampoline and optional ftrace-backed kprobes are added by config, and ftrace instrumentation is stripped from the simulator object. This indicates the arch uses instruction simulation for a subset of probed instructions.
