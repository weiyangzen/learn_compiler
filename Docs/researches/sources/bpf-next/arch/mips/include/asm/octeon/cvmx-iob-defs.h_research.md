# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-iob-defs.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-iob-defs.h`
- Purpose: register and bitfield definitions for the IOB block, including credit counters, inbound/outbound match logic, interrupt status, FAU timeout, and packet error capture.
- Important symbols: address macros for `CVMX_IOB_CTL_STATUS`, `INT_ENB`, `INT_SUM`, `FAU_TIMEOUT`, `PKT_ERR`, match/data registers, and DID credit windows; unions describe generic and family-specific layouts for BIST, control, counter registers, inbound/outbound match masks, packet error, and credit fields.
- Dependencies/integration: relies on `CVMX_ADD_IO_SEG` and endianness macros; intended for low-level bus/IO pipeline setup and diagnostics.
- Risks/study notes: several families remove or repurpose fields (`CN68XX` interrupt unions are fully reserved, some control bits differ), so consumers must not assume a single stable layout across chips.
