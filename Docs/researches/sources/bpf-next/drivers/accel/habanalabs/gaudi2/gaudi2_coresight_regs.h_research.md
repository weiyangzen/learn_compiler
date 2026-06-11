# Research: sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2_coresight_regs.h

Source group: `group-000984-5a02df836762`
Grouped report: `Docs/researches/groups/group-000984-5a02df836762_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2_coresight_regs.h`
- Purpose: defines normalized per-block register offsets for CoreSight components by subtracting each register symbol from a representative block base. This lets `gaudi2_coresight.c` add offsets to arbitrary per-instance base addresses.
- Important symbols/config:
  - Families of offset macros for FUNNEL (`mmFUNNEL_*_OFFSET`), ETF (`mmETF_*_OFFSET`), STM (`mmSTM_*_OFFSET`), SPMU (`mmSPMU_*_OFFSET`), and BMON (`mmBMON_*_OFFSET`).
  - Generic unlock aliases: `mmCORESIGHT_UNLOCK_REGISTER_OFFSET` and `mmCORESIGHT_UNLOCK_STATUS_REGISTER_OFFSET`, both mapped to STM lock access/status offsets and reused across unit types.
- Dependencies:
  - Requires generated Gaudi2 register definitions from `gaudi2_masks.h` -> `asic_reg/gaudi2_regs.h`.
  - Includes public CoreSight enum definitions from `../include/gaudi2/gaudi2_coresight.h` and private ASIC constants from `gaudi2P.h`.
- Integration role: this file is the abstraction layer that makes the large base-address arrays in `gaudi2_coresight.c` workable; the C code never hardcodes raw offsets.
- Risks:
  - Every offset assumes register layouts are identical across all instances of a component class; any block-specific layout deviation would cause incorrect MMIO.
  - The representative register chosen is usually DCORE0/TPC0-based, so regenerated hardware headers must preserve structural equivalence.
- Study notes: treat this as generated-layout glue, not policy. The interesting behavior lives in the C file; this header just establishes address arithmetic.
