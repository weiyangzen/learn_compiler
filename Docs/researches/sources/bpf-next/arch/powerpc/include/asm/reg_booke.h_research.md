# Research: sources/bpf-next/arch/powerpc/include/asm/reg_booke.h

Source group: `group-000816-01d56537312d`
Grouped report: `Docs/researches/groups/group-000816-01d56537312d_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/reg_booke.h`
- Book E specialization of the register namespace. It extends `reg.h` with Book E MSR fields, default kernel/user MSR presets, a large Book E SPR map, debug/watchpoint control bits, timer control/status bits, MMU/TLB assist registers, and helper accessors for thread-management registers.
- Key symbols include `MSR_GS/UCL​E/SPE/CM`, Book3E 64-bit `MSR_KERNEL`/`MSR_USER64`, SPRNs for `IVOR*`, `MAS*`, `DBCR*`, `DBSR`, `TCR/TSR`, `L1CSR*`, `L2CSR0`, `BUCSR`, `EPCR`, and inline asm `mftmr()`/`mttmr()`.
- Dependencies are `asm/ppc-opcode.h` plus macros and bit positions inherited from `reg.h`; it is conditionally included via `CONFIG_BOOKE`, so exception, MMU, timer, and debug code for Book E variants depend on it.
- Risks/study notes: this file intentionally redefines some SPRNs that conflict with “classic” PPC, so include order and config selection matter; several macros alias the same bits for different CPU subfamilies (`ESR_DST`/`ESR_ST`, `DBCR0_IC`/`DBCR0_ICMP`), and debug/timer bit layouts differ for `CONFIG_PPC_E500`.
