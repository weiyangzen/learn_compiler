# Research: sources/bpf-next/arch/microblaze/include/asm/ftrace.h

Source group: `group-000764-b290c94ae7f3`
Grouped report: `Docs/researches/groups/group-000764-b290c94ae7f3_research.md`

## `sources/bpf-next/arch/microblaze/include/asm/ftrace.h`
Purpose: MicroBlaze ftrace interface definitions. It sets `MCOUNT_ADDR`, `MCOUNT_INSN_SIZE`, declares `_mcount`, `ftrace_call_graph`, `prepare_ftrace_return`, and leaves `dyn_arch_ftrace` empty; `ftrace_call_adjust()` is identity because relocation site equals call address.
