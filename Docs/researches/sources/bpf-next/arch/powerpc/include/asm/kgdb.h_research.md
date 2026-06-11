# Research: sources/bpf-next/arch/powerpc/include/asm/kgdb.h

Source group: `group-000813-7089b9bd6623`
Grouped report: `Docs/researches/groups/group-000813-7089b9bd6623_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/kgdb.h`
KGDB architecture constants for PowerPC. It defines breakpoint encoding (`BREAK_INSTR`, `arch_kgdb_breakpoint()`), register-buffer sizes (`NUMREGBYTES`, `NUMCRITREGBYTES`, `BUFMAX`), and architecture limits (`DBG_MAX_REG_NUM`) with different sizing logic for PPC64, generic PPC32, and E500. Integration role is to align remote-debug protocol register packing with PPC register files and trap instructions. Risk/study note: buffer-size formulas are configuration-sensitive and effectively protocol ABI, so adding/removing saved registers must stay synchronized with the KGDB stub implementation.
