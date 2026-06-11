# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_coresight.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi/gaudi_coresight.h`
- Purpose: hand-written enumerations indexing Gaudi CoreSight-related debug blocks.
- Important symbols/config: enum families for STM, ETF, funnel, BMON, and SPMU blocks, each defining a contiguous index space from `*_FIRST` to `*_LAST`; covers MME, DMA IF, CPU, DMA channels, PCIe, MMU, PSOC, NICs, and TPC EMLs.
- Dependencies: standalone; likely used with arrays of debug block descriptors/register bases elsewhere.
- Integration role: symbolic indexing for debug/trace/performance-monitor infrastructure rather than raw register access.
- Risks: ordering is the ABI for any parallel arrays; one visible oddity is `GAUDI_FUNNEL_SRAM_Y3_X4` appearing before `Y3_X3`, and `GAUDI_SPMU_MME2_MME2_ACC` has a duplicated token, both signs that consumers should treat names carefully and not infer ordering semantics beyond the enum values.
- Study notes: the number and grouping of debug endpoints mirrors the physical floorplan and interconnect topology more than software subsystem boundaries.
