# Research: sources/binutils-gdb/include/vms/egsy.h

Source group: `group-000492-023ebf691a69`
Grouped report: `Docs/researches/groups/group-000492-023ebf691a69_research.md`

## `sources/binutils-gdb/include/vms/egsy.h`
- Purpose: provides the common external prefix for extended symbol records plus the bit definitions for symbol flags.
- Important symbols: `EGSY__W_FLAGS` gives the offset of `flags`; `EGSY__V_*` defines semantic bits such as `WEAK`, `DEF`, `REL`, `COMM`, `NORM`, and `QUAD_VAL`.
- Data model: `struct vms_egsy` contains entry type/size, one-byte data type, one-byte pad, then `flags[2]`.
- Integration role: reused as the header in `egst.h`, `esdf.h`, and `esrf.h`, so it is the shared ABI surface for several symbol record variants.
- Risks/study notes: several flags are marked reserved; code should preserve unknown bits when rewriting records.
