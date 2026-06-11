# Research: sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2_masks.h

Source group: `group-000984-5a02df836762`
Grouped report: `Docs/researches/groups/group-000984-5a02df836762_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/gaudi2/gaudi2_masks.h`
- Purpose: collects convenience masks and bit encodings for common Gaudi2 control/status registers, especially queue-manager, MMU, sync-manager, PCIe, MME, TPC, CGM, and ROT paths.
- Important symbols/config:
  - Queue-manager presets: `QMAN_GLBL_ERR_CFG_*`, `QMAN_MAKE_TRUSTED`, `QMAN_ENABLE`, `PDMA0_QMAN_ENABLE`, `PDMA1_QMAN_ENABLE`, stop/flush masks.
  - Idle-state masks: `QM_IDLE_MASK`, `QM_ARC_IDLE_MASK`, `MME_ARCH_IDLE_MASK`, `TPC_IDLE_MASK`, `CGM_IDLE_MASK`.
  - MMU/security helpers: `MMU_STATIC_MULTI_PAGE_SIZE_HOP4_PAGE_SIZE_MASK`, `STLB_HOP_CONFIGURATION_ONLY_LARGE_PAGE_MASK`, `AXUSER_HB_SEC_*`, `MMUBP_ASID_MASK`.
  - Misc hardware bits: `SM_CQ_L2H_*`, `ROT_MSS_HALT_*`, sync-manager SOB sign bits, PCIe interrupt and MSI-X address-match masks.
- Dependencies: entirely built on generated register-field names from `../include/gaudi2/asic_reg/gaudi2_regs.h`; several macros rely on Linux helpers like `GENMASK`, `BIT`, and `REG_FIELD_MASK`.
- Integration role:
  - Supplies reusable bit encodings for the rest of the Gaudi2 driver. In this subset, `gaudi2_coresight.c` uses `MMUBP_ASID_MASK` when programming PSOC trace AXUSER fields.
  - Encapsulates low-level register-field packing so call sites stay readable.
- Risks:
  - These are hand-composed masks over generated shift/mask constants; if the underlying register definitions change, stale composites will compile but misprogram hardware.
  - Some macros encode policy, not just fields, for example “trusted” or “enable” presets; callers must know the semantic assumptions baked into them.
- Study notes: separate “field extraction helpers” from “full preset values.” The latter are more brittle because they assume desired mode, not just bit placement.
