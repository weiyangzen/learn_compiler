## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h`

Partial chunk of an AMDGPU NBIF 6.1 ASIC register bitfield header. The visible code is entirely C preprocessor definitions for hardware register field shifts and masks, grouped by generated `addressBlock` comments. It has no functions, types, includes, or executable logic in this chunk.

Purpose: provide symbolic bit positions and masks for NBIF/PCIe-related MMIO register fields so driver code can compose, extract, and update hardware register values without hard-coded bit numbers.

Important symbols/configuration:
- `*_SHIFT` macros dominate the first part, using the convention `REGISTER__FIELD__SHIFT`.
- Later `*_MASK` macros start at `//MASK`, using `REGISTER__FIELD__MASK`.
- Visible functional areas include:
  - Doorbell and HDP flush registers: `DOORBELL_SELFRING_*`, `GPU_HDP_FLUSH_REQ`, `GPU_HDP_FLUSH_DONE`.
  - Mailbox registers: `MAILBOX_*`, `BIF_VMHV_MAILBOX`.
  - RCC/PCIe strap fields for devices/functions: many `RCC*_PORT_STRAP*`, `RCC_DEV*_EPF*_STRAP*` definitions.
  - Reset and FLR control/status/mask fields: `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `DEV0_PF*_FLR_RST_CTRL`, `BIF_*_INTR_*`, `BIF_PF0_VF_FLR_*`.
  - Misc NBIF controls: BME error logs, DMA attribute override, virtual wire controls, clock/deep-sleep controls, SMN controls, performance counters.
  - RAS controls: `BIF_RAS_LEAF*_CTRL`, `BIF_IOHUB_RAS_IH_CNTL`.
  - PCIe power/LTR/sticky restore fields: `RCC_PFC_*` and `RCCPFCAMDGFXAZ_*`.
  - MSI-X table/PBA definitions for vectors `0..31`: `PCIEMSIX_VECT*_ADDR_*`, `*_MSG_DATA`, `*_CONTROL`, `PCIEMSIX_PBA`.
  - PCI config-space masks: `VENDOR_ID`, `COMMAND`, `STATUS`, PCIe capability, MSI/MSI-X, AER, VC, serial number, BAR resize-related fields.
- The chunk begins mid-definition, so the first visible `_LOG__CLEAR_UR_ATOMIC_OPCODE__SHIFT` line is incomplete context.

Dependencies and integration role:
- Depends only on the C preprocessor. Consumers likely combine these with register address definitions and helper macros elsewhere in the AMDGPU driver.
- This file is ABI/hardware-interface relevant: values encode the NBIF 6.1 register layout and must match silicon documentation.
- Register-access code will use these constants for bit masking/shifting during PCIe setup, SR-IOV, FLR/reset handling, RAS/error reporting, MSI/MSI-X setup, doorbell aperture setup, and power-management transitions.

Risks:
- All macros are global; generic names like `COMMAND__BUS_MASTER_EN__MASK` or `STATUS__...` can collide if included too broadly.
- Generated register headers are brittle: a single wrong shift/mask silently corrupts hardware programming.
- Many repeated per-PF/per-VF definitions invite copy/paste or generation errors; review should compare against the authoritative register database, not nearby patterns alone.
- `L`-suffixed masks such as `0xFFFFFFFFL` rely on C integer sizing/sign behavior; consumers should use appropriate unsigned register types.
- Partial chunk visibility means include guards, generation metadata, and earlier/later paired definitions are not visible here.

Study notes:
- Treat this as data, not logic. The key is understanding naming: `REGISTER__FIELD__SHIFT` gives bit offset, `REGISTER__FIELD__MASK` gives the field mask.
- The file maps several NBIF subdomains: RCC straps, reset/FLR, BIF misc, RAS, PCIe config space, MSI-X, and SYSHUB indirect registers.
- For driver changes, search for the exact macro name in consumers before editing; edits affect low-level hardware programming paths.
