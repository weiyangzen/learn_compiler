## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 4.3.0 register shift/mask header. It exposes C preprocessor constants for hardware register bitfields, not executable logic. The visible slice defines bit positions and masks for NBIF/BIF, RCC, GDC, SWUS/SUM/SUC, shadow PCI config, PF/VF, mailbox, HDP flush, BACO/power, GPIO/pad, and PCIe capability/configuration fields.

Important symbol patterns:

- Every field generally has `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- BACO/power controls include `BIF_BACO_EXIT_TIMER*`, `BIF_MP1_INTR_CTRL__BACO_EXIT_DONE`, `BIF_S5_MEM_POWER_CTRL*`, `CLDO_*`, and `SMNCLK_SEL`.
- SR-IOV/GPU IOV surfaces are prominent: `VF_REGWR_EN`, `VF_DOORBELL_EN`, `VF_FB_EN`, matching `*_STATUS` registers, `RCC_GPUIOV_REGION`, `*_GPUIOV_CFG_SIZE`, and VF PCI config symbols under `BIF_CFG_DEV0_EPF0_VF0_0_*`.
- PCIe/root-complex configuration is covered by many `RCC_*` registers: bus numbers, requester IDs, payload/read request sizes, peer FB offsets, link control, straps, VDM support, margining parameters, and device/function lists.
- Strap registers such as `RCC_BIF_STRAP0..6`, `RCC_DEV0_PORT_STRAP*`, and `RCC_DEV0_EPF{0,1}_STRAP*` encode hardware configuration defaults/capabilities: PCIe generation enable/disable, SR-IOV, ATS/PASID, BAR sizing, MSI/MSI-X, AER/ACS, FLR, LTR, DOE, power management, vendor/device/class IDs.
- PF mailbox and hypervisor/VM communication fields appear in `BIF_BX_PF_MAILBOX_*` and `BIF_BX_PF_BIF_VMHV_MAILBOX`.
- HDP/coherency and GPU engine flush fields appear in `BIF_BX_PF_GPU_HDP_FLUSH_REQ` and `BIF_BX_PF_GPU_HDP_FLUSH_DONE`, with bits for `CP0..CP9`, `SDMA0..1`, and reserved engines.
- PCI config-space style definitions for VF0 include vendor/device IDs, command/status, BARs, ROM BAR, capability pointer, PCIe device/link capability/control/status fields.

Dependencies and integration role: this header is meant to be included by AMDGPU driver code that reads/writes NBIO registers through MMIO/SMN/config-space helper macros. The masks/shifts are hardware ABI definitions: correctness depends on matching the NBIO 4.3.0 register address header and the actual ASIC register layout. The visible file does not define register addresses or helper functions; it only supplies field metadata.

Risks and caveats:

- The chunk starts mid-file, so include guards, license text, earlier register fields, and later fields are not visible.
- These constants are hardware-contract data. A wrong mask/shift can silently corrupt unrelated bits in MMIO/config writes.
- Several fields are status or clear-on-write style, for example `CLEAR_*`, `*_ACK`, `*_VALID`, and `WPTR_OVERFLOW_CLEAR`; callers must know write semantics from the hardware spec.
- Many registers expose security/isolation-relevant controls: VF register write enable, doorbell enable, framebuffer enable, SR-IOV, ATS/PASID, ACS, peer memory offsets, and mailbox paths.
- `VF0..VF30` are defined repeatedly; no `VF31` is visible in these enable/status groups, which is worth preserving if generating loops.
- Some masks are 16-bit-style without full `0x0000...` width, while most are 32-bit `...L`; consumers should avoid assuming uniform register width from formatting alone.

Study notes: read this file as a register map, not as normal C logic. The key workflow is identifying a register block comment, then pairing each `__SHIFT` with its `MASK` for use in field extraction or composition. For driver changes, cross-check any touched field against the corresponding address header and nearby AMDGPU code paths that perform `REG_GET_FIELD`, `REG_SET_FIELD`, or raw mask operations.
