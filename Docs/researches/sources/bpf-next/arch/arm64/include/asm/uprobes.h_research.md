# Research: sources/bpf-next/arch/arm64/include/asm/uprobes.h

Source group: `group-000730-1c1cc0b1c6aa`
Grouped report: `Docs/researches/groups/group-000730-1c1cc0b1c6aa_research.md`

## `sources/bpf-next/arch/arm64/include/asm/uprobes.h`
Purpose: arm64 architecture definitions for user-space probes.

Important symbols/configuration: `UPROBE_SWBP_INSN`, `UPROBE_SWBP_INSN_SIZE`, `struct arch_uprobe`, empty `struct arch_uprobe_task`, and handlers `uprobe_brk_handler()` plus `uprobe_single_step_handler()` with a stubbed `DBG_HOOK_ERROR` fallback when `CONFIG_UPROBES` is off.

Dependencies/integration: depends on arm64 breakpoint encodings, debug monitors, and probe instruction decoding.

Risks/study notes: `arch_uprobe` stores both original instruction and execute-out-of-line copy plus `simulate`; consumers must honor endianness via `__le32`.
