# Research: sources/bpf-next/drivers/net/dsa/bcm_sf2_regs.h

Source group: `group-002365-8f2f2bff162d`
Grouped report: `Docs/researches/groups/group-002365-8f2f2bff162d_research.md`

## `sources/bpf-next/drivers/net/dsa/bcm_sf2_regs.h`
- Purpose: register map and bitfield definitions for the SF2 switch core, interrupt blocks, ACB, CFP, LED control, and RGMII/override registers.
- Important symbols/config:
  `enum bcm_sf2_reg_offs` indexes indirect register-offset tables.
  Macros like `CORE_STS_OVERRIDE_*`, `CORE_CFP_*`, `ACB_*`, `P_IRQ_MASK`, `SF2_NUM_EGRESS_QUEUES`, and `CFP_NUM_RULES` drive most of the other files.
- Dependencies: consumed by `bcm_sf2.c`, `bcm_sf2.h`, and `bcm_sf2_cfp.c`.
- Integration role: ABI-like hardware contract for this driver subset; per-SoC code maps abstract indices to concrete offsets, then these macros define in-register semantics.
- Risks:
  correctness depends on pairing these generic field macros with the right per-SoC offset tables.
  Some register families have alternate layouts (`*_IMP2`, `*_GMIIP2_PORT`), so using the wrong accessor path is easy when extending support.
- Study notes: treat this as the hardware dictionary. The CFP section is especially important because the TCAM packing code writes raw words built from these macros.
