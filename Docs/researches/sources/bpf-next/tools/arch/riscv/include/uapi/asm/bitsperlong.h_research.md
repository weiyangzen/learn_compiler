# Research: sources/bpf-next/tools/arch/riscv/include/uapi/asm/bitsperlong.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/riscv/include/uapi/asm/bitsperlong.h`
- Purpose: defines RISC-V word size from pointer size.
- Important symbols and deps: `__BITS_PER_LONG (__SIZEOF_POINTER__ * 8)` with generic include.
- Integration/risk/study notes: simpler than config-macro-based variants; correctness relies on toolchain pointer model.
