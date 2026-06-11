# Research: sources/bpf-next/arch/arm/probes/kprobes/core.h

Source group: `group-000718-380f1359265a`
Grouped report: `Docs/researches/groups/group-000718-380f1359265a_research.md`

## `sources/bpf-next/arch/arm/probes/kprobes/core.h`
- Purpose: internal kprobes ARM backend declarations.
- Important symbols: breakpoint opcode constants, `kprobes_remove_breakpoint()`, `kprobe_decode_ldmstm()`, `kprobe_decode_insn_t`, and extern declarations for action/checker tables.
- Dependencies: `CONFIG_THUMB2_KERNEL` selects exported table sets.
- Integration role: thin coordination header between `core.c`, action files, and decoders.
- Risks: breakpoint constants must remain reserved and unique; function pointer typedef `kprobe_decode_insn_t` is the key ABI between `core.c` and ISA-specific decode frontends.
