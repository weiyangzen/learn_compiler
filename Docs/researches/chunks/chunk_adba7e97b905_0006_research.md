# Chunk Research: chunk_adba7e97b905_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 12359-14869

## Scope

This chunk is a generated C preprocessor register-field mask header slice for AMD NBIO 7.7.0 PCIe configuration-space blocks. It contains only `#define` constants and comment section markers; there are no functions, structs, inline helpers, runtime branches, or storage definitions in this line range.

The visible range begins in the middle of the `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS` field list, continues through the rest of `DEV0_EPF5` PCIe extended capability masks, then defines complete or mostly complete register-field masks for:

- `nbio_nbif0_bif_cfg_dev2_epf6_bifcfgdecp` / `BIF_CFG_DEV2_EPF6_*`
- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` / `BIF_CFG_DEV0_EPF6_*`
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp` / `BIF_CFG_DEV0_EPF7_*`
- The beginning of `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` / `BIF_CFG_DEV1_EPF0_*`, ending just after `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST` starts

## APIs and Provided Symbols

The API surface is a macro namespace consumed by AMDGPU/NBIO register access code. Each register field is represented by paired constants:

- `...__FIELD__SHIFT`: bit offset for a field.
- `...__FIELD_MASK`: bit mask for the same field.

The chunk exposes PCI/PCIe configuration-space field macros for standard header fields, capability lists, power management, MSI/MSI-X, PCIe link/device controls, advanced error reporting, BAR enhanced capability, dynamic power allocation, ACS, PASID, and ARI. Consumers are expected to combine these macros with register address macros from companion headers, commonly by masking, shifting, and composing raw register values.

Important visible register groups include:

- `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_MASK`, `..._UNCORR_ERR_SEVERITY`, `..._CORR_ERR_STATUS`, `..._CORR_ERR_MASK`, `..._ADV_ERR_CAP_CNTL`, `..._HDR_LOG0..3`, and `..._TLP_PREFIX_LOG0..3` for AER status/control and logged TLP data.
- `BIF_CFG_DEV0_EPF5_PCIE_BAR1..6_CAP` and `..._BAR1..6_CNTL` with BAR sizing, index, total count, and supported upper-size fields.
- `BIF_CFG_DEV0_EPF5_PCIE_PWR_BUDGET_*`, `..._DPA_*`, `..._ACS_*`, `..._PASID_*`, and `..._ARI_*` extended capability fields.
- `BIF_CFG_DEV2_EPF6_*` standard PCI config header fields, MSI/MSI-X fields, vendor-specific PCIe extended capability fields, selected AER/correctable-error fields, BAR capabilities, power budget, DPA, ACS, PASID, and ARI fields.
- `BIF_CFG_DEV0_EPF6_*` standard PCI config header fields plus a broader PCIe capability set, including `STATUS`, `PMI_CAP_LIST`, `PMI_CAP`, USB-like `SBRN`, `FLADJ`, `DBESL_DBESLD`, `DEVICE_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, and `LINK_STATUS2`.
- `BIF_CFG_DEV0_EPF7_*` standard PCI config header fields plus MSI/MSI-X, vendor-specific PCIe extended capability, correctable-error status, header/TLP prefix logs, BAR capabilities, power budget, DPA, ACS, PASID, and ARI fields.
- `BIF_CFG_DEV1_EPF0_*` standard PCI config header fields through `PCIE_CAP_LIST`, with the following `PCIE_CAP` block outside this chunk.

## Control Flow

There is no executable control flow in this chunk. The practical "flow" is declarative and ordered by hardware register layout:

1. Continue the `DEV0_EPF5` AER and extended capability definitions from the previous chunk.
2. Start a new address block for `DEV2_EPF6`, moving from base PCI configuration header fields into PCIe capabilities, interrupt capabilities, AER/logging, and additional PCIe extended capabilities.
3. Start a new address block for `DEV0_EPF6`, with a larger endpoint-function register set than `DEV2_EPF6`, including PCIe capability version 2 fields.
4. Start a new address block for `DEV0_EPF7`, similar to `DEV2_EPF6` in shape and omitting the richer `DEVICE_CAP2`/`CNTL2` subset visible for `DEV0_EPF6`.
5. Start `DEV1_EPF0`, which continues in the next chunk.

Any runtime behavior is introduced only by downstream C code that reads or writes NBIO/PCIe registers using these constants.

## State and Data Model

The state modeled here is hardware state, not C memory state. Each macro describes a bit position or mask in a hardware register field:

- Standard PCI command/status-style state: I/O, memory, bus-master, SERR, interrupt disable, revision/class, BAR base addresses, subsystem IDs, ROM base address, interrupt pin/line, and latency/min-grant/max-latency fields.
- PCIe capability state: device capabilities, device control, link capabilities/status, payload/read-request sizing, relaxed ordering, no-snoop, extended tag, function-level reset, link width/speed/training, slot clock, and data-link active status.
- Interrupt state: MSI address/data/pending fields and MSI-X table/PBA/function mask fields.
- Error-reporting state: uncorrectable AER status/mask/severity fields, correctable error status/mask fields, advanced error capability/control bits, TLP header logs, and TLP prefix logs.
- Extended capabilities: vendor-specific scratch/header fields, BAR enhanced capability fields, power budget data, DPA substates and power allocation, ACS access control bits, PASID enable/capability bits, and ARI forwarding/function-group bits.

Most field widths are visible from masks. Examples include full 32-bit data/log fields (`0xFFFFFFFFL`), byte-sized config fields (`0xFFL`), 16-bit capability list fields, and individual status/control bits. Multi-bit fields include payload size, link width, power budget data, DPA latency values, BAR size fields, PASID width, ACS egress vector size, and PCIe Gen2 capability fields.

## Dependencies

This chunk depends on conventions and companion definitions outside the visible range:

- Register address/offset macros are expected in a matching `nbio_7_7_0_offset.h` or neighboring generated header; this chunk provides masks and shifts only.
- Consumers rely on Linux/AMDGPU register helper macros or open-coded bit manipulation to apply `MASK` and `SHIFT` constants.
- The namespace assumes NBIO hardware naming: `BIF_CFG_DEV<device>_EPF<function>_...`, where the endpoint-function address block is part of the generated register database.
- The previous chunk contains the start of `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS`; this chunk starts with only the final status masks for that block before moving to `..._UNCORR_ERR_MASK`.
- The next chunk contains the continuation of `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST` and subsequent `DEV1_EPF0` PCIe capability fields.

No local include, macro guard, or type dependency appears inside this slice; those are file-level concerns outside this range.

## Risks and Maintenance Notes

- Because this file is generated hardware metadata, manual edits are high risk. A wrong mask or shift silently changes hardware register interpretation and can affect PCIe link setup, power management, error handling, interrupt setup, or virtualization/isolation features.
- The chunk mixes complete and partial logical blocks. `DEV0_EPF5` and `DEV1_EPF0` are both cut by chunk boundaries, so per-file synthesis must avoid treating this chunk as a standalone complete description of either address block.
- Similar-looking endpoint-function blocks are not identical. `DEV0_EPF6` includes `STATUS`, `PMI_CAP_LIST`, `PMI_CAP`, `DEVICE_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, and `LINK_STATUS2`, while `DEV2_EPF6` and `DEV0_EPF7` in this chunk expose a smaller set. Consumers should not assume all `EPF6` or `EPF7` macro families have the same registers.
- AER fields use repeated error names across status, mask, and severity registers. Confusing `..._STATUS_MASK`, `..._MASK_MASK`, and `..._SEVERITY_MASK` is easy because the field names and bit positions are intentionally parallel.
- Some macros end in doubled semantic terms such as `..._MASK_MASK` because the register field itself is named `*_MASK`; this is expected generated naming, not necessarily a typo.
- Constants use an `L` suffix. Downstream code should keep type promotion in mind when composing wider values or comparing against unsigned register reads.

## Unresolved Cross-Chunk References

- The beginning of `BIF_CFG_DEV0_EPF5_PCIE_UNCORR_ERR_STATUS` is immediately before line 12359. This chunk only sees the tail end of that register's mask constants.
- The `DEV0_EPF5` address block starts before this chunk. Vendor-specific, base PCI, MSI/MSI-X, and earlier PCIe capability fields for `DEV0_EPF5` must be researched in prior chunks.
- `BIF_CFG_DEV1_EPF0_PCIE_CAP_LIST` starts at the end of this chunk, but its paired `CAP_ID` and `NEXT_PTR` masks and all subsequent `DEV1_EPF0_PCIE_CAP`/device/link fields continue after line 14869.
- File-level include guards, generation provenance, and any shared macro helpers are outside this line range.
