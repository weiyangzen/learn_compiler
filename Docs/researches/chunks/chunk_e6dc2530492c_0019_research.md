# Chunk Research: chunk_e6dc2530492c_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 43979-46447

## Scope

This chunk is a middle slice of a generated AMD NBIO 7.2.0 register shift/mask header. It contains preprocessor constants only: no C functions, structs, storage, includes, or executable branches. The visible API is the set of `#define` constants that name bit positions with `__SHIFT` and bit masks with `_MASK` for RCC/PCIe endpoint, downstream, and strap registers.

The chunk contains 2,139 `#define` lines. It starts inside `RCC_STRAP2_RCC_DEV0_EPF1_STRAP2`, continues through many endpoint-function strap groups for device/function combinations, then covers RCC port-decode blocks for devices 0, 1, and 2. It ends inside `RCC_DWN_DEV2_DN_PCIE_BUS_CNTL`.

## APIs And Register Surface

The macros are compile-time hardware ABI constants. Driver code that includes this header can combine the `_MASK` and `__SHIFT` values with companion register-address macros to encode values into register writes or extract fields from register reads.

Visible macro families include:

- `RCC_STRAP2_RCC_DEV0_EPF1_STRAP*`: tail of device 0 function 1 strap definitions, including PCIe capability straps such as DPA, DSN, VC, MSI multi-message capability, PASID support, subsystem IDs, MSI/MSI-X enablement, power management, atomic, FLR, PME, interrupt pin, BAR aperture, class code, and vendor ID.
- `RCC_DEV0_EPF2_STRAP*` through `RCC_DEV0_EPF7_STRAP*`: repeated endpoint-function strap definitions for additional functions of device 0. These expose device/revision IDs, function enable bits, D-state support, AER/ACS/ATS/PASID capability fields where present, MSI/MSI-X controls, subsystem/vendor/class IDs, and BAR aperture straps.
- `RCC_DEV1_EPF0_STRAP*` through `RCC_DEV1_EPF5_STRAP*`: similar endpoint-function strap maps for device 1 functions 0 through 5.
- `RCC_DEV2_EPF0_STRAP*` through `RCC_DEV2_EPF2_STRAP*`: similar endpoint-function strap maps for device 2 functions 0 through 2.
- `RCC_DEV0_2_RCC_*`, `RCC_DEV1_RCC_*`, and `RCC_DEV2_RCC_*`: per-device RCC port-decode control fields. These include VDM support, bus control, feature control, link control, common link control, requester-ID restore, LTR switch control, memory-hub arbitration, and PCIe margining parameter controls.
- `RCC_EP_DEV0_2_EP_PCIE_*`, `RCC_EP_DEV1_EP_PCIE_*`, and `RCC_EP_DEV2_EP_PCIE_*`: endpoint PCIe control, interrupt, status, LTR, DPA, requester-ID, error-control, RX/TX, strap, and link-speed fields.
- `RCC_DWN_DEV0_2_DN_PCIE_*`, `RCC_DWN_DEV1_DN_PCIE_*`, and the beginning of `RCC_DWN_DEV2_DN_PCIE_*`: downstream-port control fields for reserved/scratch registers, PCIe control, config control, RX control, bus control, decode-to-hidden-register enables, and downstream strap fields.
- `RCC_DWNP_DEV0_2_*` and `RCC_DWNP_DEV1_*`: downstream-port PCIe error, RX, link-speed, link-control, strap, and LTR message fields.

## Control Flow

There is no executable control flow in this chunk. The logical ordering is generated data layout:

1. Complete the visible tail of device 0 function 1 strap 2 definitions.
2. Emit repeated endpoint-function strap register fields across device 0 functions, device 1 functions, and device 2 functions.
3. Enter address blocks for device-level RCC port-decode registers.
4. For each visible device block, emit endpoint PCIe registers, downstream PCIe registers, and downstream-port helper registers.
5. Stop partway through the downstream device 2 bus-control definitions.

Runtime control flow lives in external AMDGPU/NBIO code that selects a register address, reads or writes it, and applies these constants for field extraction or insertion. This chunk only supplies field geometry.

## State

The chunk defines no mutable software state. It describes hardware state fields such as:

- PCIe endpoint identity and discovery straps: device ID, major/minor revision ID, class code, vendor ID, subsystem ID, subsystem vendor ID, and function enable bits.
- PCIe capability straps: AER, ACS, ATS, DPA, DSN, VC, PASID, MSI, MSI-X, FLR, atomic operation support, resize BAR, PME, D1/D2 support, power enable, clock power management, and auxiliary power support.
- BAR/aperture controls: aperture enable, prefetchable enable, 64-bit BAR selection, and per-function aperture variants.
- Device-level RCC controls: bus-number/device-number/function-number fields, error reporting behavior, atomic routing, extended tag override, poisoned completion behavior, CRS support, LTSSM mode, link-down reset, and margining parameter fields.
- PCIe endpoint runtime/status controls: interrupt enables/status bits for correctable, nonfatal, fatal, user-detected, miscellaneous, and power-state-change events; TX/RX ordering, TPH, PASID error handling, completion timeout, requester ID, LTR, DPA capability/control, PME service timer, and link speed strap enables.
- Downstream-port state: hardware-init write locks, unsupported-request reporting, FLR extension mode, immediate PMI disable, AER completion timeout handling, decode to hidden registers, downstream strap function enablement, and LTR message info.

Most masks are 32-bit values with an `L` suffix, matching the generated header convention. Some fields are single-bit flags, while others are packed multi-bit fields such as ID values, MSI multi-message capability, PASID width, bus/device/function IDs, AER header log timeout, DPA latency/allocation, and PCIe margining parameters.

## Dependencies

Direct dependencies are limited to the C preprocessor and the generated AMD register-header naming convention. Useful interpretation depends on adjacent generated files and driver call sites:

- Companion NBIO 7.2.0 register offset/address headers provide the actual register addresses that pair with these field masks and shifts.
- AMDGPU NBIO, PCIe, SR-IOV, reset, power-management, and error-handling code supplies the read-modify-write sequences that use these constants.
- Hardware documentation or generator metadata is required for reset values, legal field values, side effects, access permissions, and sequencing constraints.

The `addressBlock` comments visible in the chunk identify generated register-map regions such as `nbio_nbif0_rcc_dev0_RCCPORTDEC`, `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, `nbio_nbif0_rcc_dwn_dev0_RCCPORTDEC`, and analogous device 1/device 2 blocks. The comments are not consumed by C, but they are useful for correlating the macros with hardware register-map partitions.

## Risks

- This is hardware ABI data. Any incorrect shift or mask can silently program the wrong PCIe capability, error path, interrupt bit, requester ID, LTR field, DPA value, or link-control field.
- The chunk is highly repetitive across devices and functions. Manual changes risk desynchronizing equivalent fields between `DEV0`, `DEV1`, `DEV2`, and endpoint functions.
- Some register comments appear without fields in this line range, such as empty `STRAP7`, `STRAP10`, `STRAP11`, and `STRAP12` markers. A consumer should not infer a complete register field map from comments alone.
- Similar names are easy to confuse: endpoint blocks (`RCC_EP_*`), downstream blocks (`RCC_DWN_*`), downstream-port blocks (`RCC_DWNP_*`), and strap blocks have overlapping PCIe terms but different hardware scope.
- Several masks cover full 32-bit registers (`0xFFFFFFFFL`) for reserved or scratch registers. Code must preserve reserved bits unless the hardware contract says a full-width write is valid.
- Field availability differs by function. For example, some functions expose ATS, DSN, aperture, or strap fields that other function groups in the chunk do not visibly define.

## Unresolved Cross-Chunk References

- The chunk begins at line 43979 inside `RCC_STRAP2_RCC_DEV0_EPF1_STRAP2`. Earlier shift definitions for the same register, including no-soft-reset, resize BAR, PASID width, MSI per-vector mask capability, AER, ACS, and ATS fields, are in the previous chunk.
- The chunk ends at line 46447 inside `RCC_DWN_DEV2_DN_PCIE_BUS_CNTL`. The mask for `AER_CPL_TIMEOUT_RO_DIS_SWDN` and following `RCC_DWN_DEV2_DN_PCIE_CFG_CNTL`, downstream strap, and `RCC_DWNP_DEV2_*` definitions continue in the next chunk.
- Register address macros are not present in this shift/mask header slice; they must be resolved from the matching NBIO 7.2.0 offset/address header.
- The actual users of these macros, legal values, write ordering, reset defaults, and ASIC feature gating are not visible here and must be resolved from AMDGPU NBIO/PCIe call sites or hardware reference material.
