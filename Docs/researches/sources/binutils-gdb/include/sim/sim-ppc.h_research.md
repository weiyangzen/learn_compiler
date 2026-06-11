# Research: sources/binutils-gdb/include/sim/sim-ppc.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-ppc.h`
- Purpose: massive PowerPC simulator/GDB register-number ABI.
- Important symbols: enums for GPRs, FPRs, Altivec VRs, SPE upper/full registers, segment registers, miscellaneous registers, and 1024 SPR slots; count constants; `sim_spr_register_name`.
- Integration role: standardizes every major PPC architectural register class so generic fetch/store and GDB remote views can work uniformly.
- Risks/study notes: this is highly ABI-sensitive and extremely large; enum ordering must stay stable; consumers should use provided count constants instead of hardcoding ranges; many SPR numbers are placeholders without symbolic meaning unless mapped elsewhere.
