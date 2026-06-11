## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated register-field mask header for AMD NBIO 6.1. It contains only preprocessor constants, primarily `__SHIFT` and `__MASK` macros, and serves as a hardware definition layer for code that reads/writes NBIF/BIF/PCIe registers. It is ABI-relevant in the hardware sense: these constants encode the contract between driver code and register layouts.

Visible content is organized by `addressBlock` comments and large macro families:

- `BIF_CFG_DEV0_SWDS1_*`: PCIe configuration/capability-space style fields for a device/slot/link path. The chunk covers link status/control, slot capability/control/status, device cap/control2, MSI, subsystem ID, vendor-specific enhanced caps, virtual channel caps, device serial number, AER, lane equalization, and ACS. These macros define bitfields for standard PCIe features such as link width/speed, hotplug, MSI enable/address/data, AER status/mask/severity, equalization presets, and ACS redirect/translation controls.
- `BIF_BX_PF*_*`: PF-scoped NBIF/BIF controls. Important groups include MMIO indirect access (`MM_INDEX`, `MM_DATA`), BIOS/SBIOS scratch registers, interrupt controls for RLC/VCE/UVD, GFX MMIO CAM remap registers, bus control, reset control, doorbell control, HDP flush control, BACO power-state sequencing, ring buffer registers, mailbox transport, and VDDGFX aperture/comparator registers.
- `RCC_*`: root-complex/configuration-control related fields, including SR-IOV function identification, device ID/revision straps, endpoint/downstream port PCIe controls, LTR/DPA settings, link speed straps, and error-reporting control.
- `SHADOW_*`, `SUC_*`, `SUM_*`: shadow or indexed config access windows, likely used to mirror bridge/config-space state or indirect register access.
- `BIFC_*`, `NBIF_*`, `SMN_MST_*`: global NBIF/BIF miscellaneous policy knobs, including VC allocation, DMA attribute overrides, BME error logs, vwire reset/change control, clock gating/deep sleep, SDP/GSI/HST arbitration, and performance counter control.

Dependencies and integration role:
- This header does not stand alone; it is meant to be consumed by low-level driver code that already knows the register addresses and access method.
- The naming strongly suggests pairing with register-offset headers and MMIO helpers elsewhere in the AMDGPU/NBIO stack.
- The `addressBlock` comments are important integration cues: they partition fields by hardware block and help callers choose the correct indexed window or PF/EP/DN instance.

Risks and sharp edges visible in the chunk:
- The file is highly repetitive; copy/paste errors would be hard to spot, especially across lane 0-15 equalization controls and PF/function variants.
- Many fields are `RESERVED`; callers must avoid writing arbitrary values or blasting whole registers.
- Status, mask, severity, and clear bits are all present for AER/BME/doorbell/mailbox-like logic; confusing them would cause silent misbehavior.
- Power/reset/FLR/BACO/VDDGFX/doorbell fields are operationally sensitive and likely require strict sequencing that this header does not encode.
- Some masks imply alignment semantics, e.g. fields shifted by `0x2` with low bits masked off; callers must write pre-aligned addresses, not raw byte values.
- This is only a partial chunk; the final `BIFC_PERF_CNTL_0` group is truncated, so performance-counter coverage is incomplete here.

Study notes:
- Read this file by macro family, not linearly. Start with `BIF_CFG_DEV0_SWDS1_*` for PCIe capability-space semantics, then PF-scoped `BIF_BX_PF1_*`, then global `BIFC_*`/`NBIF_*`.
- For each field, use `MASK` and `SHIFT` together; neither is meaningful alone.
- Treat this header as declarative metadata. Actual behavior depends on the code that applies read-modify-write sequences and on hardware documentation not shown in the chunk.
- The most semantically dense areas in this slice are AER (`PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_*`), doorbell/mailbox control, BACO sequencing, and DMA/BME error handling.
