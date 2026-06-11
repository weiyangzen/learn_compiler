# Research: sources/bpf-next/arch/arm/mach-omap2/prm-regbits-33xx.h

Source group: `group-000706-5cf40a7e8efe`
Grouped report: `Docs/researches/groups/group-000706-5cf40a7e8efe_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/prm-regbits-33xx.h`
- Purpose: AM33xx PRM register-bit definitions for power state, memory bank state, logic retention, and global reset control.
- Important symbols: `AM33XX_LASTPOWERSTATEENTERED_MASK`, `AM33XX_LOWPOWERSTATECHANGE_MASK`, `AM33XX_LOGICSTATEST_MASK`, and the various `*_MEM_*` masks used by powerdomain ops.
- Dependencies/integration: used heavily by `prm33xx.c` powerdomain methods and reset code.
- Risks/study notes: bank/state masks are per-domain and not universally applicable; consumers must combine them with `powerdomain` metadata rather than hardcoding assumptions.
