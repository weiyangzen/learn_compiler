## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a generated-style AMD NBIO 7.2.0 register bitfield header. It defines `__SHIFT` and `_MASK` macros for MMIO/config-space fields used by AMDGPU NBIO/BIF code to compose, extract, and test register values without hard-coded bit constants.

Important symbol groups visible here:

- Reset control/status: `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL*`, `DEV{0,1,2}_PF{0..7}_FLR_RST_CTRL`, `BIF_PF_FLR_RST`, `SELF_SOFT_RST_2`.
- Interrupt status/mask registers: `BIF_INST_RESET_INTR_STS/MASK`, `BIF_PF_FLR_INTR_STS/MASK`, `BIF_D3HOTD0_INTR_STS/MASK`, `BIF_POWER_INTR_STS/MASK`, `BIF_PF_DSTATE_INTR_STS/MASK`.
- Power/D-state tracking: `BIF_DEV{0,1,2}_PF{0..7}_DSTATE_VALUE`, `BIF_PORT{0,1,2}_DSTATE_VALUE`, `DEV*_PF*_D3HOTD0_RST_CTRL`.
- RAS block fields: `BIFL_RAS_CENTRAL_CNTL/STATUS`, `BIFL_RAS_LEAF{0..3}_CTRL/STATUS`, `BIFL_IOHUB_RAS_IH_CNTL`, `BIFL_RAS_VWR_FROM_IOHUB`.
- SION decoder/credit/config fields: `SION_CL{0,1,2}_*`, `SION_CNTL_REG0/1`.
- PCI/PCIe config-space fields for `BIF_CFG_DEV0_EPF0_0_*`: vendor/device IDs, command/status, BARs, PM capability, PCIe capability, MSI/MSI-X, VSEC, VC capability/resource fields.

The macros follow a consistent contract: field shift values are bit positions, and masks are pre-shifted constants. Consumers are expected to use patterns like `(value & FIELD_MASK) >> FIELD_SHIFT` or `(field << FIELD_SHIFT) & FIELD_MASK`. Many masks are 16-bit PCI config fields, while most NBIO/BIF fields are 32-bit with `L` suffix.

Dependencies are implicit: this file provides constants only and has no functions, structs, includes, or runtime behavior in the chunk. It depends on the surrounding AMDGPU register-header convention and companion address/register definition headers that name register offsets. Integration-wise, it is ABI/binary-tooling relevant because incorrect masks or shifts directly alter hardware register programming for reset flows, SR-IOV/PF/VF behavior, PCIe link state, interrupts, RAS signaling, MSI/MSI-X, and power-state transitions.

Risks are typical for generated hardware headers: duplicated patterned blocks can hide copy/paste or generator errors; masks with similar names such as `*_MASK_MASK` are legitimate but easy to misuse; PF/VF reset enable bits differ between `DEV0_PF0_FLR_RST_CTRL` and the simpler PF1-PF7/DEV1/DEV2 variants; several fields are multi-bit timeouts/statuses, not booleans. Since the chunk begins mid-definition and ends mid-line at `BIF_CFG_DEV0_`, this is only a partial view and should not be treated as the complete header.

Study notes: read this alongside the matching register offset header and call sites that use `REG_SET_FIELD`, `REG_GET_FIELD`, or equivalent AMDGPU macros. Pay special attention to reset and interrupt status/mask pairs, because status, mask, and control macros share nearly identical names but are not interchangeable.
