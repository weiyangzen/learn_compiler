# Chunk Research: chunk_8b40321810f3_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 24234-26576

## Scope

This chunk is a generated-style C header fragment that exposes register offset macros for AMD NBIO 7.2.0 PCIe/NBIO configuration spaces. It contains no functions, types, inline logic, or executable statements. Its API surface is the set of `#define` constants named `reg...` and companion `..._BASE_IDX` constants.

The requested range begins inside an existing `nbio_pcie0_bifplr6_cfgdecp` address block and ends inside the `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block.

## Address Blocks And Macro Families

The first visible family is the tail of `regBIFPLR6_1_*`, whose block header is immediately before this chunk. Visible macros cover PCI/PCIe bridge configuration and extended capabilities at offsets around `0x3fff7bfc3c03` through `0x3fff7bfc3d32`. This includes bridge status and resource windows, MSI, PCIe capability registers, VC resources, device serial number, AER, ACS, DPC, data link feature, lane equalization, lane margining, CCIX/ESM capability registers, and 20GT/25GT ESM per-lane equalization controls.

Three complete root-complex address blocks appear next:

- `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`, base address `0xfffe00041000`, macros prefixed `regBIF_CFG_DEV0_RC1_`.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, base address `0xfffe00042000`, macros prefixed `regBIF_CFG_DEV1_RC1_`.
- `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, base address `0xfffe00043000`, macros prefixed `regBIF_CFG_DEV2_RC1_`.

The three RC blocks have a repeated layout. Each declares standard PCI config header aliases (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header fields), bridge windows, MSI, PCIe capability, VC, AER/root error, lane error/equalization, ACS, data link feature, 16GT link controls/status/parity, 16GT lane equalization, and margining port/lane control/status registers.

The last visible family starts `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, base address `0xfffe12100000`, macros prefixed `regBIF_CFG_DEV0_EPF0_1_`. This chunk includes its standard endpoint PCI/PCIe config space, MSI/MSI-X, VC/AER/lane/ACS/DPC/data-link/link-speed/margining/CCIX portions, then endpoint-specific ATS, Page Request, PASID, SR-IOV, VF BAR resize, and GPU IOV vendor-specific registers. The visible GPU IOV area includes mailbox/context/FB-region controls, per-VF frame-buffer registers from `VF0_FB` through `VF30_FB`, and scheduler windows for `UVDSCH`, `VCESCH`, `GFXSCH`, and the beginning of `UVD1SCH` through `UVD1SCH_DW3`.

## API Surface

Consumers include this header to reference hardware register offsets by symbolic macro name. Each register macro maps to a numeric offset constant; each `..._BASE_IDX` macro maps to base index `5` in this chunk. Typical downstream APIs are AMDGPU register access helpers/macros that combine a `reg...` offset and base index with an NBIO instance or MMIO/config accessor.

Several macro names intentionally alias the same offset because PCI configuration dwords contain multiple fields. Examples include `COMMAND` and `STATUS` sharing a dword, `DEVICE_CNTL` and `DEVICE_STATUS` sharing a dword, MSI message address/data aliases, ACS cap/control aliases, SR-IOV initial/total VF aliases, and lane control/status aliases. Callers are expected to pair these offsets with field masks/shifts from corresponding generated header files, not infer field layout from this file alone.

## Control Flow

There is no runtime control flow. The only compile-time behavior is macro substitution. Inclusion order matters only insofar as these names must be visible before use and must not be redefined differently by another header.

The logical flow in the generated table is address-block ordering:

1. Finish `BIFPLR6_1` bridge/port register offset declarations.
2. Declare three similar root-complex configuration blocks for device 0, 1, and 2.
3. Begin endpoint function 0 configuration for device 0, including virtualization extensions.

## State And Hardware Semantics

The macros represent addresses into hardware-backed PCIe/NBIO configuration state. The actual mutable state is in hardware registers, not in this header. Reads and writes through these symbols can affect link training/status, error reporting, interrupt routing, bridge apertures, virtual channels, ACS/DPC behavior, margining/equalization, ATS/PASID/page request behavior, SR-IOV VF exposure, VF BAR sizing, and GPU IOV partition/scheduler state.

The visible state is highly structured:

- Root-complex blocks are replicated at predictable address strides: `DEV0_RC1`, `DEV1_RC1`, and `DEV2_RC1` use equivalent layouts at progressively higher offsets.
- Endpoint `EPF0_1` starts a larger virtualization-oriented surface, with SR-IOV and GPU IOV controls after the base PCIe capability region.
- Per-lane macros often share dwords across adjacent lanes or across control/status fields, so field masks from sibling mask/shift headers are required for safe bit-level access.

## Dependencies

This header depends on the generated AMD ASIC register naming convention used under `drivers/gpu/drm/amd/include/asic_reg/`. It is normally paired with corresponding mask/shift headers for bitfields and with AMDGPU/NBIO code that knows which base index maps to which register aperture.

External semantic dependencies include PCI/PCIe configuration-space layout and AMD-specific NBIO register definitions. The file itself does not include or define accessors; it only provides constants consumed by other driver code.

## Risks

The main risk is treating overlapping dword macros as independent registers. Many names share the same offset and require field-level masks to avoid clobbering unrelated bits.

Another risk is using macros from the wrong replicated block. `BIFPLR6_1`, `DEV*_RC1`, and `DEV0_EPF0_1` names are structurally similar but target different hardware blocks and base addresses.

All visible `..._BASE_IDX` values are `5`; if a consumer assumes a different base index or bypasses the generated base-index mechanism, accesses may resolve to the wrong MMIO/config aperture.

The chunk ends in the middle of the `EPF0_1` GPU IOV scheduler-register sequence. Any analysis of the complete scheduler surface, trailing endpoint-function registers, or subsequent endpoint functions requires the next chunk.

## Unresolved Cross-Chunk References

The `BIFPLR6_1` address-block header and its first PCI config macros are before line 24234, so the full start address-block context is partially cross-chunk.

The `EPF0_1` block continues after line 26576. The visible tail stops at `regBIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD1SCH_DW3`, so later `UVD1SCH` dwords and any following EPF0 or EPF1 definitions are unresolved here.

Bitfield definitions are not present in this offset header. Any definitive statement about register fields, write-one-to-clear behavior, reserved bits, or side effects requires the matching mask/shift headers and downstream accessor sites.
