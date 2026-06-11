# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_guc_regs.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_guc_regs.h`
- Purpose: central MMIO/register-bit definitions for GuC/HuC interaction, DMA loading, doorbells, interrupts, and VF-visible GuC signaling.
- Important symbols: `GUC_STATUS` and boot/auth fields (`GS_AUTH_STATUS_*`, `GS_BOOTROM_*`), doorbell registers (`DRBREGL/U`, `GUC_NUM_DOORBELLS`), DMA programming (`DMA_ADDR_*`, `DMA_CTRL`, `DMA_GUC_WOPCM_OFFSET`), interrupt bits (`GUC_INTR_*`), and packed ABI struct `struct guc_doorbell_info`.
- Dependencies: Linux bitfield helpers via `regs/xe_reg_defs.h`; consumers must understand `XE_REG_OPTION_VF` and `REG_FIELD_PREP/GENMASK`.
- Integration role: used by GuC firmware bring-up, doorbell allocation/enablement, HuC load flow, TLB invalidation, and SR-IOV VF/PF signaling paths.
- Risks: duplicate `GUC_TLB_INV_CR` definition appears twice; many values encode hardware ABI directly, so bit mistakes or platform misuse are high impact. `struct guc_doorbell_info` is layout-sensitive due to `__packed`.
- Study notes: separate “boot/auth/load” registers from “runtime messaging/interrupt” registers; note which offsets are VF-accessible and which are PVC-specific (`PVC_GUC_TLB_INV_DESC*`).
