# Chunk Research: chunk_30ab5ada57d7_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

Line range: 7366-9842

## Scope

This chunk is a generated AMD NBIO 7.11.0 register bitfield slice. It contains preprocessor constants only: 2,119 `#define` entries describing `_SHIFT` and `_MASK` values for 352 visible register names. There are no C functions, structs, enums, storage definitions, or executable control-flow constructs in this line range.

The chunk starts in the middle of the `BIF_CFG_DEV0_EPF1_LINK_STATUS2` register: line 7366 provides only `BIF_CFG_DEV0_EPF1_LINK_STATUS2__DRS_MESSAGE_RECEIVED_MASK`, while the corresponding field shifts and earlier masks are in the previous chunk. It ends in the middle of `BIF_CFG_DEV2_EPF0_HEADER`: lines 9841-9842 provide the two shift constants, while its mask constants continue after this chunk.

## APIs and Exports

The exported interface is a macro namespace for register field extraction and construction. Consumers combine a register offset from the paired `nbio_7_11_0_offset.h` header with these `_SHIFT` and `_MASK` constants, normally through AMDGPU helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, manual `(value & MASK) >> SHIFT`, or masked writes.

Visible exported macro groups include:

- `BIF_CFG_DEV0_EPF1_*` field constants for the latter part of endpoint function 1 configuration space.
- `BIF_CFG_DEV0_EPF2_*` field constants for endpoint function 2 configuration space, beginning at address block `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` on line 8762.
- `BIF_CFG_DEV2_EPF0_*` field constants for the beginning of device 2 endpoint function 0 configuration space, beginning at address block `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` on line 9771.

The macros follow the file-wide naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the unshifted register mask value.
- Register comments such as `//BIF_CFG_DEV0_EPF2_DEVICE_CNTL` separate fields by hardware register but are not compiled symbols.

## Register Families Covered

For `BIF_CFG_DEV0_EPF1`, this chunk covers MSI/MSI-X, vendor-specific PCIe extended capability fields, device serial number, AER status/mask/severity/capability/log fields, resizable BAR controls, power budgeting, dynamic power allocation, secondary PCIe capability fields, lane equalization, ACS/ATS/PASID/page-request/multicast/LTR/ARI/SR-IOV/DLF/16GT PHY/margining/VF resizable BAR/RTR fields.

For `BIF_CFG_DEV0_EPF2`, this chunk starts from conventional PCI config header fields: vendor/device IDs, command/status, revision/class/cache/latency/header/BIST, base address registers, subsystem IDs, ROM base, capability pointer, interrupt/min-grant/max-latency, vendor and PMI capability blocks, PCIe capability/device/link/device2/link2 blocks, MSI/MSI-X, SATA capability and indirect data/index fields, vendor-specific PCIe capability fields, AER fields, resizable BAR, power budget, DPA, ACS, PASID, ARI, and RTR.

For `BIF_CFG_DEV2_EPF0`, this chunk includes only the beginning of the config header: vendor/device IDs, command/status, revision/interface/class/cache/latency, and the two shift constants for `HEADER`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative: register comment, field shifts, then field masks. That ordering matters for human review and generated-header diffing, but the C preprocessor exposes all macros globally after inclusion.

At runtime, control flow belongs to consumers such as `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`, which includes both `nbio_7_11_0_offset.h` and this mask header. This chunk supplies constants used by those consumers to encode/decode hardware register fields.

## State Model

No software state is allocated or mutated here. The represented state is hardware state in NBIO/PCIe configuration registers:

- Capability-list metadata and next pointers.
- MSI/MSI-X interrupt enable, address, data, mask, and pending state.
- PCIe AER status, mask, severity, ECRC, and TLP/header log state.
- Link training/equalization, 16GT PHY, lane margining, and lane error state.
- ACS, ATS, PASID, SR-IOV, ARI, LTR, multicast, page request, DPA, and RTR capability/control/status state.
- BAR and VF BAR sizing/control state.
- Conventional PCI config header identity, class, command/status, BAR, ROM, interrupt, and capability-pointer state.

The constants do not say which fields are read-only, write-1-to-clear, sticky, strap-derived, or side-effecting. That behavior must be inferred from hardware specifications or consumer code outside this chunk.

## Dependencies

This header has a local include guard `_nbio_7_11_0_SH_MASK_HEADER` and no `#include` dependencies of its own. It depends structurally on the matching offset header because masks and shifts need a register address symbol from `nbio_7_11_0_offset.h` to be useful.

Known direct include site for this specific mask header:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`, which includes `nbio/nbio_7_11_0_offset.h` and `nbio/nbio_7_11_0_sh_mask.h`.

The display resource files for DCN 3.5/3.5.1 include the matching offset header but not this mask header in the inspected tree, so this chunk's macros appear primarily tied to NBIO 7.11 AMDGPU register programming paths.

## Risks

- Boundary incompleteness: the first and last logical registers are split across chunk boundaries. A merged report should connect `BIF_CFG_DEV0_EPF1_LINK_STATUS2` with the previous chunk and `BIF_CFG_DEV2_EPF0_HEADER` with the next chunk.
- Macro mismatch risk: generated `_SHIFT` and `_MASK` constants must match the paired offset/default headers and hardware register specification. A single incorrect mask can silently corrupt neighboring bits during `REG_SET_FIELD` operations.
- Name collision risk is controlled by long register prefixes, but the macros are global preprocessor symbols once included.
- Width/sign risk is low but present: masks use `L` suffixes and include 8-, 16-, and 32-bit values. Consumers must use suitably wide unsigned types when shifting or masking.
- Hardware side effects are not documented here. AER status/log fields, MSI/MSI-X control, BAR controls, SR-IOV, ACS, PASID, and DPA fields can affect interrupt routing, PCIe error reporting, resource sizing, isolation, or power behavior when written by consumer code.
- Repetition risk: many EPF0/EPF1/EPF2 blocks share near-identical field layouts. Manual patches to generated headers are error-prone and should be avoided in favor of regenerating from the authoritative register database.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF1_LINK_STATUS2`: this chunk contains only the final `DRS_MESSAGE_RECEIVED_MASK`; the register's comment, shifts, and earlier masks are before line 7366.
- `BIF_CFG_DEV0_EPF1` start: this chunk begins partway through the endpoint-function-1 configuration-space block. Earlier conventional PCI/PCIe capability fields are in previous chunks.
- `BIF_CFG_DEV0_EPF2` continuation: this chunk includes a substantial but not complete EPF2 block. Additional EPF2 capabilities may continue after line 9842 only if they occur after the visible `DEV2_EPF0` transition in later chunks.
- `BIF_CFG_DEV2_EPF0_HEADER`: this chunk ends after `HEADER_TYPE__SHIFT` and `DEVICE_TYPE__SHIFT`; `HEADER_TYPE_MASK`, `DEVICE_TYPE_MASK`, `BIST`, BARs, adapter ID, and later DEV2/EPF0 fields continue in the next chunk.
- Whole-file integration with `nbio_7_11_0_offset.h` and any default-value header is outside this chunk and should be verified at merged-report time.
