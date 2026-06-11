## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 7.7.0 PCIe/BIF configuration blocks. It contains only preprocessor constants: per-register field shift values and masks used by driver code to read, compose, and modify hardware register values.

Important visible symbol families:

- `BIFPLR1_0_*`: tail end of PLR1 definitions, including 25GT lane equalization presets for lanes 2-15, CCIX transaction capability/control, and 32GT link capability/control/status fields.
- `BIFPLR2_0_*`: large PCIe root/bridge configuration block under `addressBlock: nbio_pcie0_bifplr2_cfgdecp`.
- Standard PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/header/BIST, bus numbering, I/O and memory base/limit windows, ROM base, interrupt line/pin.
- PCIe capability fields: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, slot/root controls, and PCIe capability v2 fields.
- Advanced PCIe features: MSI, SSID, VSEC, VC resources, device serial number, AER uncorrectable/correctable error status/mask/severity, root error reporting, ACS, multicast, L1 PM substates, DPC, RP PIO logs, DLF, 16GT PHY, ESM, and margining.
- Repeated lane groups: lanes 0-15 for equalization at base PCIe, 16GT equalization, and margining control/status. These use consistent nibble/byte layouts such as TX preset masks `0x0F`/`0xF0` or margining payload mask `0xFF00`.

Dependencies are purely textual/preprocessor-level. This file depends on consumers knowing the register addresses from companion address headers and using these `*_SHIFT`/`*_MASK` macros with MMIO/config-space access helpers. No functions, structs, includes, or runtime code are visible in this chunk.

Integration role: this header is ABI-adjacent hardware interface metadata for the AMD DRM driver. It lets implementation code avoid hard-coded bit positions when programming NBIO PCIe configuration registers, especially for link training/equalization, power management, error handling, MSI, ACS isolation, DPC containment, and PCIe extended capabilities.

Risks and gotchas:

- The file is generated-looking and highly repetitive; manual edits are error-prone and can silently corrupt hardware programming.
- Many fields are write-sensitive control/status bits. Confusing `STATUS`, `MASK`, `SEVERITY`, and `CNTL` variants could change error reporting or link behavior.
- Some macro names end with doubled semantic suffixes, e.g. `..._ERR_MASK__DLP_ERR_MASK_MASK`, which is awkward but likely intentional from register/field naming.
- Masks use `L` suffix constants and include 32-bit full masks like `0xFFFFFFFFL`; consumers should use appropriately sized unsigned types to avoid sign/width surprises on unusual build targets.
- The chunk begins and ends mid-file, so include guards, generation metadata, earlier register families, and the completion of the final `LANE_13_MARGINING_LANE_CNTL` block are not visible.

Study notes: read this as a hardware register map, not algorithmic code. The naming pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. To extract a field, mask then shift; to set a field, shift then mask. Pay attention to repeated lane definitions because they reveal the per-lane register layout is uniform across lanes and across several PCIe feature generations.
