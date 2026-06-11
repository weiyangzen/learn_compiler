# Research: sources/bpf-next/tools/arch/mips/include/uapi/asm/bitsperlong.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/mips/include/uapi/asm/bitsperlong.h`
- Purpose: publishes MIPS word size via `_MIPS_SZLONG`.
- Important symbols and deps: `__BITS_PER_LONG _MIPS_SZLONG`, then `asm-generic/bitsperlong.h`.
- Integration/risk/study notes: structure layout correctness depends on `_MIPS_SZLONG` being provided consistently by the toolchain.
