## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD NBIO 7.7.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, primarily for `BIFPLR1_0_*` PCI/PCIe configuration-space and enhanced-capability registers. There are no functions, structs, or executable logic visible.

Important symbol pattern:

- `REGISTER__FIELD__SHIFT` gives the bit position.
- `REGISTER__FIELD_MASK` gives the raw bit mask.
- Register groups are introduced by comments such as `//BIFPLR1_0_DEVICE_CNTL`.
- Constants use hexadecimal literals, usually with `L` suffix.

Major visible register domains:

- PCI bridge/config basics: `IO_BASE_LIMIT`, `SECONDARY_STATUS`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`, ROM base, interrupt line/pin, adapter/subsystem IDs.
- Power management: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- PCIe capability core: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root control/status, `DEVICE_CAP2/CNTL2`, `LINK_CAP2/CNTL2/STATUS2`.
- MSI and MSI mapping: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data registers, `MSI_MAP_CAP`.
- PCIe enhanced capabilities: vendor-specific, virtual channel, device serial number, AER, secondary PCIe, ACS, multicast, L1 PM substate, DPC, ESM, DLF, PHY 16GT, margining, CCIX.
- Per-lane repeated definitions: lane 0-15 equalization controls, 16GT equalization controls, margining lane control/status, ESM 20GT/25GT lane preset fields.

Dependencies are implicit: this file is meant to be included by AMDGPU/NBIO code that already knows the register addresses and uses these masks/shifts with MMIO or PCI config-space access helpers. The visible chunk only provides field metadata; it does not define accessors, register offsets, enum values, or validation helpers.

Integration role: this header acts as an ABI/hardware-description layer between driver code and NBIO/PCIe hardware registers. Callers can compose writes with masks/shifts or decode register reads without hard-coding bit positions. Because many fields mirror PCIe capability layouts, it likely supports initialization, link training, AER/DPC handling, power management, ACS/isolation, lane equalization, and diagnostics for AMD GPU PCIe root/bridge logic.

Risks and maintenance notes:

- Any wrong mask/shift silently corrupts hardware programming; these constants should be treated as hardware-contract data.
- Several field names include repeated suffixes such as `*_MASK_MASK` for mask-register fields; this is intentional naming from the register schema but easy to misuse.
- Literal suffix `L` can vary in width by platform, though Linux kernel builds normally constrain this; callers should still use appropriate unsigned register-width types.
- Repeated lane blocks are highly mechanical. Copy/paste or generator errors would be hard to detect by inspection unless compared against the source register specification.
- This chunk begins and ends mid-file, so include guards, license text, register address companions, and later truncated definitions are not visible.

Study notes: read this file as a map, not as behavior. For any driver code using `BIFPLR1_0_*`, match the register name first, then verify whether the caller expects a raw mask, a shifted value, or an unshifted field value. The especially safety-sensitive areas are AER/DPC error status/mask/severity, ACS control, link speed/equalization controls, and power-management/L1 substate fields.
