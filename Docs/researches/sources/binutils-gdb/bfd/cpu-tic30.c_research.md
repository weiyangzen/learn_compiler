# Research: sources/binutils-gdb/bfd/cpu-tic30.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-tic30.c`
- Purpose: single-node BFD descriptor for TI TMS320C30.
- Important symbols/deps: exports `bfd_tic30_arch`; fixed 32-bit word/address, 8-bit byte, section alignment power 2, default BFD hooks.
- Integration/risk/study: no variant logic exists here; any ABI or machine split would require introducing machine numbers and a compatibility policy.
