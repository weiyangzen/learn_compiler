## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for NBIO/PCIe configuration space. It defines C preprocessor constants for register field shifts and masks, using the naming pattern:

`<register>__<field>__SHIFT` and `<register>__<field>_MASK`

The visible content is data-only: no functions, structs, includes, or runtime logic appear in this slice.

Important symbol groups visible:

- `BIFPLR1_1_*`: PCIe link/root-port capability and control fields for one PCIe function/block.
- `BIFPLR2_1_*`: a second address block beginning at `// addressBlock: nbio_pcie1_bifplr2_cfgdecp`, covering standard PCI/PCIe config-space fields.
- PCI/PCIe base config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields, bridge bus/window registers, ROM base, interrupt line/pin.
- PCI capabilities: `PMI_*`, `PCIE_*`, `MSI_*`, `SSID_*`, `MSI_MAP_*`, vendor-specific capability headers.
- PCIe link/device controls: `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, `SLOT_*`, `ROOT_*`.
- Advanced error reporting: `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header/prefix logs, root error command/status/source ID.
- Downstream port containment / PIO logging: `PCIE_DPC_*`, `PCIE_RP_PIO_*`, `PCIE_RP_PIO_HDR_LOG*`, `PCIE_RP_PIO_PREFIX_LOG*`.
- Link power management: `PCIE_L1_PM_SUB_*` with L1.1/L1.2 support, enable, restore-time, and threshold fields.
- Equalization / high-speed PCIe features: `LINK_STATUS_16GT`, lane equalization controls for lanes 0-15, `LINK_CAP_32GT`, `LINK_CNTL_32GT`, `LINK_STATUS_32GT`.
- Lane margining: `PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_*`, and per-lane `LANE_N_MARGINING_LANE_CNTL/STATUS`.
- ESM/CCIX-related capability fields: `PCIE_ESM_*`, `PCIE_CCIX_*`, ESM data-rate capability bitmaps, ESM control/status, and per-lane 20GT/25GT equalization controls.
- Data Link Feature capability/status: `DATA_LINK_FEATURE_CAP` and `DATA_LINK_FEATURE_STATUS`.

Dependencies and integration role:

- These macros are intended to be consumed by AMDGPU/NBIO register access code elsewhere, most likely through read-modify-write helpers that apply `MASK` and `SHIFT` constants to packed register values.
- The masks use `L` suffix integer constants and assume C preprocessor expansion into kernel C code.
- The visible file slice is ABI/hardware-interface relevant: the constants encode hardware register layout and PCIe capability layout. Any mismatch can cause incorrect device initialization, power management, error handling, link training, or diagnostics.

Risks:

- This chunk starts mid-definition (`_MC_RCV1__MC_RECEIVE_1__SHIFT`) and ends truncated at `BIFPLR2_1_PCIE_LANE_2_`, so the full header context, include guards, generated provenance, and neighboring address definitions are not visible.
- Repeated lane macros are highly mechanical. Copy/paste or generator mistakes would be hard to spot manually but could affect only one lane.
- Several fields have identical bit positions across status/mask/severity registers; confusing `_STATUS`, `_MASK`, and `_SEVERITY` symbols would silently target the wrong register semantics.
- Register names include nested `MASK_MASK` forms, for example `BIFPLR2_1_PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`; awkward naming is expected from generation but easy to misuse in manual code.
- Reserved fields are exposed as full-register masks in places such as `LINK_CAP_16GT`, `LINK_CNTL_16GT`, `DEVICE_STATUS2`, `SLOT_CNTL2`, and `SLOT_STATUS2`; callers should avoid treating reserved masks as permission to write arbitrary bits.

Study notes:

- Treat this file as a hardware schema, not business logic.
- Learn the naming convention first: register name, field name, then `SHIFT` or `MASK`.
- For extracting fields, the intended pattern is conceptually `(value & FIELD_MASK) >> FIELD_SHIFT`.
- For setting fields, callers must clear with `~FIELD_MASK`, shift the new value by `FIELD_SHIFT`, then mask.
- The visible PCIe areas map closely to standard PCI/PCIe capability structures, while the AMD/NBIO prefixes identify the concrete ASIC block/register instance.
