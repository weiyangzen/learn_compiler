# Chunk Research: chunk_8d9f7b3ccb74_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 46480-48935

## Scope

This chunk is part of a generated AMDGPU NBIO 7.0 register shift/mask header. It contains preprocessor-only register field definitions for PCI/PCIe configuration-space blocks under `BIF_CFG_*`; there are no C functions, structs, variables, or executable statements in this range.

The chunk covers the tail of `BIF_CFG_DEV0_EPF7_1`, all visible definitions for `BIF_CFG_DEV1_EPF0_1`, and the start of `BIF_CFG_DEV1_EPF1_1`. It defines 2,138 macros in the requested range: 1,067 `__SHIFT` macros and 1,071 `_MASK` macros.

## API Surface

The exported API is a large set of C preprocessor constants. The naming scheme is:

- `BIF_CFG_<device>_<function>_1_<register>__<field>__SHIFT`
- `BIF_CFG_<device>_<function>_1_<register>__<field>_MASK`

These macros let driver code extract, set, or compose bitfields in NBIO BIF configuration registers. Typical consumers use the `_MASK` constant to isolate or clear a field and the `__SHIFT` constant to align field values.

Major register families visible in this chunk include:

- Power-management capability/status fields: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
- Standard PCI configuration header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision registers, BARs, ROM BAR, interrupt line/pin, latency/min/max grant, and capability pointers.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe capability version 2 registers.
- MSI/MSI-X capability fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, message address/data, mask/pending registers, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- SATA capability and indirect data port fields: `SATA_CAP_0`, `SATA_CAP_1`, `SATA_IDP_INDEX`, `SATA_IDP_DATA`.
- PCIe extended capabilities: vendor-specific capability, virtual channel registers, advanced error reporting registers, BAR enhanced capability, power budget, dynamic power allocation, secondary PCIe capability, lane equalization controls, ACS, LTR, and ARI.

## Control Flow

There is no local control flow. The header contributes constants that become compile-time inputs to control flow elsewhere in the AMDGPU driver. Any branching, polling, read-modify-write sequencing, capability traversal, interrupt setup, or error handling based on these fields is outside this chunk.

The visible organization follows hardware register layout order:

1. Lines 46480-47242 finish `BIF_CFG_DEV0_EPF7_1`, starting mid-`PMI_CAP` mask list and continuing through standard PCIe, MSI/MSI-X, SATA, AER, BAR, power budget, DPA, ACS, and ARI definitions.
2. Lines 47244-48440 define `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, a complete visible register-field block for `BIF_CFG_DEV1_EPF0_1`.
3. Lines 48443-48935 define the start of `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, ending in the middle of `BIF_CFG_DEV1_EPF1_1_SATA_CAP_1`.

## State and Data Model

The chunk has no mutable software state. Its data model is the hardware register bit layout:

- Single-bit feature and status flags use one-bit masks, such as command enables, interrupt disables, PME status, error flags, link-training state, MSI enable, and MSI-X enable.
- Multi-bit fields use contiguous masks paired with shifts, such as payload sizes, link speeds, negotiated widths, completion timeout values, BAR offsets, power allocation values, AER status fields, and lane equalization presets.
- Full-register fields use broad masks such as `0xFFFFFFFFL` for log, address, mask, pending, and reserved registers.
- Reserved fields are explicitly represented in some registers, which preserves hardware layout but should not imply that consumers may safely write arbitrary values.

The repeated device/function prefixes model separate PCI endpoint/function register windows. In this chunk the prefixes are:

- `BIF_CFG_DEV0_EPF7_1`
- `BIF_CFG_DEV1_EPF0_1`
- `BIF_CFG_DEV1_EPF1_1`

## Dependencies

This header depends only on the C preprocessor and the file-level include guard defined earlier in `nbio_7_0_sh_mask.h`. It does not include other files in this chunk.

Runtime dependencies are indirect: consumers must pair these shift/mask definitions with the corresponding register offset/address definitions, usually from sibling AMDGPU ASIC register headers. Correctness depends on those offset headers and these mask headers being generated from the same NBIO 7.0 register database.

The constants are Linux-kernel-style integer literals with an `L` suffix for masks. Consumer code should handle width/sign promotion carefully when combining these constants with 32-bit register values.

## Risks

- The file is generated-style and highly repetitive. Manual edits risk silent hardware programming bugs because a one-bit shift or mask error may still compile cleanly.
- The chunk starts and ends in the middle of logical register blocks. Any standalone review of this chunk lacks the first `PMI_CAP` shift definitions for `BIF_CFG_DEV0_EPF7_1` and the remaining `SATA_CAP_1` masks plus following `BIF_CFG_DEV1_EPF1_1` definitions.
- Reserved fields are exposed as masks. Consumers should preserve reserved bits according to hardware requirements rather than treating these macros as permission to overwrite them.
- Several capability families have nearly identical definitions across endpoint/function blocks. Copy/paste or generator drift between `DEV0_EPF7`, `DEV1_EPF0`, and `DEV1_EPF1` would be difficult to spot without automated comparison against the source register spec.
- Since this header contains only compile-time constants, there are no local tests in this chunk. Validation requires build coverage plus hardware/register-spec consistency checks in consumers.

## Unresolved Cross-Chunk References

- Lines before 46480 contain the start of `BIF_CFG_DEV0_EPF7_1_PMI_CAP`, including its comment header and `__SHIFT` definitions; this chunk only contains the tail masks for that register.
- Lines after 48935 contain the rest of `BIF_CFG_DEV1_EPF1_1_SATA_CAP_1`, including at least `SATA_CAP_RESERVED2__SHIFT` and the mask definitions visible immediately after the requested range, followed by additional `DEV1_EPF1` registers.
- File-level context outside this chunk defines the include guard, preceding NBIO address blocks, and later address blocks. Those are needed to determine whether all device/function register windows are complete and consistently ordered.
- Consumer references are not visible here. Any actual API use of these macros must be resolved in AMDGPU driver source files and sibling ASIC register offset headers.
