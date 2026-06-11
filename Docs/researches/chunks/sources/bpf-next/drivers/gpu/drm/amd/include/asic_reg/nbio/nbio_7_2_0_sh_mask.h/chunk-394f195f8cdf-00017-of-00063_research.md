## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

Partial AMDGPU NBIO 7.2.0 register field mask/shift header. This chunk is pure C preprocessor data: `#define` constants mapping hardware register bitfields to `__SHIFT` and `__MASK` values. It contains no functions, types, includes, or executable logic.

Purpose: expose bit positions and masks for NBIO/BIF/PCIe-related registers so driver code can compose, extract, or test fields in MMIO/config-space register values. The visible region covers PCIe root-port/device capabilities, MSI, AER, virtual channels, ACS, data link feature, PCIe 16GT/equalization, margining, BIOS scratch, strap registers, endpoint/downstream PCIe controls, interrupt controls, DPA power allocation, LTR, requester ID, and error handling controls.

Important symbol families:
- `BIF_CFG_DEV2_RC0_*`: PCIe capability/config fields for device 2 root complex 0, including device/link/slot/root control and status, MSI, vendor-specific extended capabilities, VC resources, AER status/mask/severity, ACS, DLF, 16GT PHY, lane equalization, and lane margining.
- `BIF_BX_PF1_MM_*`: indexed MMIO access fields, with low/high offsets and data payload masks.
- `BIF_BX1_*`: PCIe index/data registers, SBIOS/BIOS scratch registers, RLC/VCE/UVD interrupt control bits, and GFX MMIO remap CAM fields.
- `RCC_STRAP1_RCC_BIF_STRAP*`: global BIF strap options controlling link generation availability, VGA/BIOS ROM behavior, ASPM/LTR timers, DLF/16GT/margining enablement, error-ignore behavior, power-break timing, and related hardware-init configuration.
- `RCC_STRAP1_RCC_DEV0_PORT_STRAP*`: downstream port strap fields for device IDs, vendor/subsystem IDs, link width/speed, payload size, ACS/AER/ARI/VC/MSI/atomic capabilities, power budget data, lane equalization presets, and routing identity.
- `RCC_STRAP1_RCC_DEV0_EPF{0,1}_STRAP*`: endpoint function strap fields for device/function enablement, SR-IOV, PASID, ATS, ACS, AER, MSI/MSI-X, DPA, BAR sizing, class/vendor IDs, power management, FLR, and aperture controls.
- `RCC_EP_DEV0_1_*` and `RCC_DWN_DEV0_1_*`: endpoint and downstream PCIe runtime control/status masks for error reporting, interrupts, hidden config decode, LTR, DPA, TX/RX behavior, requester ID, completion timeout, link speed strap enables, and soft-reset/PMI behavior.

Dependencies and integration role: this header is meant to be consumed by AMD GPU driver register access code alongside matching register offset headers. The naming convention pairs each hardware register field with `FIELD__SHIFT` and `FIELD_MASK`, enabling common read-modify-write helpers to avoid hard-coded bit arithmetic in implementation files.

Risks:
- Bitfield constants are ABI/hardware-contract data; an incorrect mask or shift can silently program the wrong hardware behavior.
- Several fields use high bits such as `0x80000000L`; consumers must use unsigned-width-safe arithmetic to avoid sign/extension issues.
- Some names contain duplicated suffixes such as `*_MASK_MASK`, reflecting register fields named `*_MASK`; consumers should not “clean up” these names casually.
- This chunk starts mid-file and ends mid-definition at `RCC_DWNP_DEV0_1_PCIE_ERR_CNTL__ERR_REPO`, so the visible text alone is not a complete compilable header.

Study notes: treat this as generated register metadata, not hand-authored logic. The main things to learn are the naming pattern, the register families, and which hardware features are represented: PCIe capabilities, AER/error policy, SR-IOV/PASID/ATS, ACS isolation, MSI/MSI-X, link training/equalization, margining, DPA, and strap-controlled hardware configuration.
