# Research: sources/bpf-next/arch/sh/include/asm/kprobes.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/asm/kprobes.h`
- Purpose/key symbols: SH kprobes contract: breakpoint instruction `0xc33a`, instruction-copy container, per-CPU control block, trampoline declaration, and min/max stack sizing helpers.
- Dependencies/integration/risks: Enabled under `CONFIG_KPROBES`, using `insn_size_t`, `pt_regs`, and current thread-info layout. Risks are architecture-specific instruction emulation limits (`MAX_INSN_SIZE`) and stack sizing based on current kernel stack position.
