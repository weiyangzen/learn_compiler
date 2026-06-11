# Research: sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_dup_eng_axuser_regs.h

Source group: `group-001000-052dec8fc41a`
Grouped report: `Docs/researches/groups/group-001000-052dec8fc41a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/gaudi2/asic_reg/arc_farm_arc0_dup_eng_axuser_regs.h`
- Purpose: auto-generated register offsets for an `AXUSER` block associated with `ARC_FARM_ARC0_DUP_ENG`.
- Important symbols/config: HB-side user fields (`HB_ASID`, `HB_MMU_BP`, `HB_STRONG_ORDER`, `HB_NO_SNOOP`, `HB_WR_REDUCTION`, `HB_RD_ATOMIC`, `HB_QOS`, `HB_RSVD`, `HB_EMEM_CPAGE`, `HB_CORE`), end-to-end coordinate, HB read/write override low/high registers, and LB-side coordinate/lock/reserved/override registers.
- Dependencies: standalone generated register-address header.
- Integration role: exposes programmable AXI user/attribute metadata for a duplicated ARC engine path, likely for MMU contexting, coherency, QoS, and routing identity.
- Risks: AXUSER programming is fabric-visible and security-sensitive; wrong ASID/MMU/protection-related values can cause isolation or translation bugs. No masks are present here, so companion mask/docs are required for safe use.
- Study notes: the split between HB and LB registers suggests separate high-bandwidth and local-bus attribute channels, with override registers intended for force-programming transactions.
