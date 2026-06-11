# Research: sources/binutils-gdb/include/sim/sim-d10v.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/sim/sim-d10v.h`
- Purpose: D10V simulator/GDB interface for memory-segment tags and register numbering.
- Important symbols: segment constants (`SIM_D10V_MEMORY_*`) distinguishing unified/insn/data and logical DMAP/IMAP spaces; `enum sim_d10v_regs`; register-bank counts.
- Integration role: lets debugger/simulator agree on how addresses are tagged and how translated spaces map conceptually.
- Risks/study notes: comments explicitly warn that virtual DMAP/IMAP accesses may cross page boundaries and require partial translations; address-space prefixes are part of the ABI surface here.
