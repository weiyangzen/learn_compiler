## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style C preprocessor header defining bitfield `__SHIFT` and `_MASK` macros for AMD NBIO 7.4 registers. It contains no functions, types, includes, or runtime logic; its role is to provide symbolic constants for packing, masking, and extracting hardware register fields.

Important visible macro groups include NBIF/BIFC controls for DMA attribute overrides, PASID checks/status, SDP disconnect behavior, performance counters, GSI arbitration, SMN master behavior, virtual wire controls, clock gating/deep sleep, power-break request, and atomic/PASID error logs. The DMA override groups are highly repetitive across device functions, for example `BIFC_DMA_ATTR_OVERRIDE_DEV0_F2_F3__...`, `DEV0_F4_F5`, and `DEV0_F6_F7`, each assigning two-bit fields across packed 32-bit registers.

The chunk also covers PCIe-facing reset and power-management state: `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `BIF_RST_MISC_CTRL*`, PF/VF FLR reset/status/mask registers, D3hot-to-D0 reset controls, D-state value registers, and reset interrupt status/mask fields. `DEV0_PF0_FLR_RST_CTRL` is more feature-rich than PF1-PF7, including VF and soft-PF controls, while later PF controls expose a smaller repeated subset.

RAS definitions appear under `nbio_nbif0_bif_ras_bif_ras_regblk`, with central control/status and leaf control/status registers. These macros distinguish error event detection, poison/parity detection, egress stall generation/propagation, and interrupt enable/status paths.

The visible PCI configuration block, `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, maps standard PCI/PCIe config-space fields for endpoint function 0: vendor/device ID, command/status, BARs, subsystem IDs, PM capability, PCIe device/link capability/control/status, MSI/MSI-X, vendor-specific extended capabilities, VC resources, and serial-number capability list. The chunk ends mid-definition at `BIF_CFG_DEV0_EPF0_0_PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST__NEXT_PTR_MASK`, so this is only a partial view.

Dependencies are purely compile-time: users need matching register address definitions elsewhere to know which register these masks apply to. The suffix convention is consistent: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the pre-shifted bit mask.

Main risks are hardware-description correctness and copy/paste generation drift. Many fields are repeated across PFs/VFs and address blocks; a single wrong mask or shift would silently target the wrong bit. Several masks use full-width or high-bit values such as `0xFFFFFFFFL`, `0x80000000L`, and 16-bit-looking masks without a full 32-bit width, so call sites must use integer types carefully enough to avoid signedness or truncation surprises.

Study notes: read this as an ABI contract with the ASIC register map, not as hand-written driver logic. The comments naming `addressBlock` boundaries are the best landmarks for navigation. When tracing behavior, search for these exact macro names or their register group prefixes in driver code that performs read-modify-write operations.
