# Chunk Research: chunk_b5b5859f92f3_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 78258-80691

## Scope

This chunk is a generated AMD NBIO 7.2.0 ASIC register shift/mask header slice. It contains C preprocessor constants and register-heading comments only; there are no functions, structs, enums, executable statements, or software-owned local variables.

The requested range starts inside `BIFPLR2_0_PCIE_ESM_CAP_5`, after that register's comment and shift definitions have already appeared before line 78258. It continues through the tail of the `BIFPLR2_0` PCIe root-port register field definitions, switches at line 79081 to `addressBlock: nbio_pcie0_bifplr3_cfgdecp`, and then defines a large portion of the `BIFPLR3_0` PCIe bridge/root-port field map. The range ends inside `BIFPLR3_0_PCIE_ESM_CAP_3`, before the remaining shift and mask definitions for that register.

Major visible register families include:

- `BIFPLR2_0` ESM capability bitmap registers, Data Link Feature capability/status registers, 16 GT/s PHY/link/equalization registers, lane margining control/status pairs for lanes 0-15, CCIX capability/control/status registers, 20 GT/s and 25 GT/s ESM equalization controls, and CCIX translation control.
- `BIFPLR3_0` conventional PCI/PCIe configuration-space style registers, including vendor/device/class/header/bridge window/MSI fields.
- `BIFPLR3_0` PCIe capability, root, device, link, slot, MSI, SSID, MSI mapping, vendor-specific, Virtual Channel, serial number, Advanced Error Reporting, Secondary PCIe, ACS, Multicast, L1 PM Substates, Downstream Port Containment, Root Port PIO, and ESM registers.

## APIs And Data Defined

The public API is the generated macro naming contract for NBIO register bitfields:

- `BIFPLR2_0_*__*__SHIFT` and `BIFPLR3_0_*__*__SHIFT` constants define bit offsets.
- Matching `BIFPLR2_0_*__*_MASK` and `BIFPLR3_0_*__*_MASK` constants define already-positioned field masks.
- `//BIFPLR*_0_*` comments group field constants by hardware register.
- The `// addressBlock: nbio_pcie0_bifplr3_cfgdecp` comment marks the transition from the `BIFPLR2_0` generated address block to the `BIFPLR3_0` block; it is not a C symbol.

Visible `BIFPLR2_0` APIs cover per-speed and per-lane PCIe feature state:

- ESM capability bitmaps map decimal GT/s rates to individual bits, including the tail of `ESM_19P2G` through `ESM_21P9G`, complete `ESM_22P0G` through `ESM_28P0G`, and related ESM/CCIX control fields.
- DLF fields expose local scaled flow-control support, local feature support bitmaps, exchange enable, remote support, and validity.
- 16 GT/s capability/status fields expose equalization completion and phase success, local/retimer parity mismatch status, and downstream/upstream transmit preset nibbles for lanes 0-15.
- Lane margining control/status pairs for lanes 0-15 expose receiver number, margin type, usage model, and payload fields.
- CCIX and ESM fields expose CCIX capability list/header fields, ESM data-rate/calibration/enable controls, 20 GT/s and 25 GT/s lane equalization presets, and optimized TLP format capability/enable bits.

Visible `BIFPLR3_0` APIs cover PCIe bridge configuration and extended capabilities:

- Base PCI configuration fields include IDs, command/status bits, class/header/BIST bytes, bus numbers, I/O and memory windows, ROM base, interrupt line/pin, bridge control, vendor capability, power-management capability/status-control, and PCIe capability registers.
- PCIe device/link/root fields include maximum payload/read-request sizes, error reporting enables, link speed/width/ASPM/link training indicators, slot/root control/status, completion timeout, ARI/atomic/LTR/OBFF/ten-bit tag features, and link status/equalization indicators.
- MSI, SSID, MSI-map, vendor-specific, Virtual Channel, device serial number, AER, Secondary PCIe, ACS, Multicast, L1 PM Substates, DPC, Root Port PIO, and ESM capability fields provide masks for feature discovery, control, status, error logs, severity/mask programming, and capability-chain traversal.
- AER and Root Port PIO groups repeat the same error categories across status, mask, severity, sys-error, and exception registers, such as DLP, completion timeout, unsupported request, ACS violation, blocked TLP, and configuration/I/O/memory UR/CA/CTO cases.

Consumers combine these field macros with register address macros from `nbio_7_2_0_offset.h`, such as `regBIFPLR2_0_PCIE_ESM_CAP_5` and `regBIFPLR3_0_PCIE_ESM_CAP_3`, plus AMDGPU register-access helpers outside this header.

## Control Flow

There is no runtime control flow in this chunk. The order is generated register-database order:

1. Finish the mask portion of `BIFPLR2_0_PCIE_ESM_CAP_5`.
2. Emit later `BIFPLR2_0` ESM, DLF, 16 GT/s, margining, CCIX, 20 GT/s, and 25 GT/s field macros.
3. Transition to the `nbio_pcie0_bifplr3_cfgdecp` address block.
4. Emit `BIFPLR3_0` conventional PCI configuration field macros.
5. Emit `BIFPLR3_0` PCIe base/extended capability field macros through the beginning of `PCIE_ESM_CAP_3`.

Runtime behavior is entirely in driver code that includes this header and performs MMIO/config-space reads or writes. This slice only provides bit offsets and masks.

## State And Invariants

The state represented here is hardware register layout, not mutable C state. Important invariants visible in this chunk:

- Each complete field normally has a coherent `__SHIFT` value and positioned `_MASK` value. Single-bit fields use one-bit masks; multi-bit nibbles, bytes, halfwords, and full 32-bit payloads use masks such as `0x0FL`, `0xFFL`, `0xFFFFL`, and `0xFFFFFFFFL`.
- Capability-list headers consistently expose `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields for enhanced capabilities, or `CAP_ID` and `NEXT_PTR` for conventional capabilities.
- Lane-repeated registers use mechanically repeated field layouts across lanes 0-15. For example, equalization preset fields and margining control/status fields retain the same shift/mask placement while changing the lane number in the macro name.
- Status, mask, severity, control, and log registers are separated by macro names only. The header does not encode read-only, write-one-to-clear, or side-effect semantics.
- Reserved fields are represented as named `RESERVED` masks in some registers. Code using these masks still needs hardware documentation or established helper behavior to know whether writes should preserve those bits.
- `BIFPLR2_0` and `BIFPLR3_0` are separate generated register namespaces. Their field macros are untyped integers, so the compiler cannot prevent mixing a field from one namespace with an address from another.
- The first and last visible register groups are split across chunk boundaries, so this chunk alone cannot validate complete shift/mask coverage for `BIFPLR2_0_PCIE_ESM_CAP_5` or `BIFPLR3_0_PCIE_ESM_CAP_3`.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`; it provides the `regBIFPLR2_0_*`, `regBIFPLR3_0_*`, and `_BASE_IDX` address macros that make these field masks usable.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes both `nbio/nbio_7_2_0_offset.h` and `nbio/nbio_7_2_0_sh_mask.h`.
- Display resource files such as `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` include the matching NBIO 7.2.0 offset header, although direct use of this exact shift/mask slice was not visible in the local text search.
- Sibling generated headers such as `nbio_7_7_0_sh_mask.h`, `nbio_7_7_0_offset.h`, `nbio_7_0_sh_mask.h`, and `nbio_7_0_default.h` provide version/default comparisons, but this file is the authoritative NBIO 7.2.0 shift/mask source.
- AMDGPU register helper macros and PCIe/NBIO driver logic outside this generated header determine actual read/modify/write sequencing, locking, polling, and error handling.

## Risks

- The chunk starts at line 78258 in the middle of `BIFPLR2_0_PCIE_ESM_CAP_5`; the register comment, all shifts, and the first two masks are outside the requested range.
- The chunk ends at line 80691 in the middle of `BIFPLR3_0_PCIE_ESM_CAP_3`; later shifts and all masks for that register are outside the requested range.
- A wrong mask or shift compiles cleanly but can silently corrupt neighboring PCIe control, error, routing, lane-training, DPC, AER, ACS, MSI, or ESM bits.
- Many fields have PCIe side effects that are not expressed here, especially error status bits, interrupt enables, DPC controls, link training/equalization controls, power-management controls, and Root Port PIO error registers.
- Repeated per-lane and repeated error-category definitions are easy to misuse through copy/paste mistakes, such as applying lane 0 fields to another lane register or mixing status/mask/severity field names.
- Generated spelling and naming are part of the API. Tokens such as `SURPDN`, `XMIT`, `CMPLT`, `UNSUPP`, and `TLP` should not be manually normalized unless generated headers and consumers are updated together.
- Because the constants are untyped preprocessor macros, there is no compile-time protection against combining `BIFPLR2_0` fields with `BIFPLR3_0` offsets, using a capability-list field against a payload register, or writing status-only fields.
- Manual edits to this generated file can diverge from the matching offset/default headers and may be overwritten by future hardware-header regeneration.

## Unresolved Cross-Chunk References

- The start of `BIFPLR2_0_PCIE_ESM_CAP_5` is before line 78258, including its comment, all `ESM_19P0G` through `ESM_21P9G` shift macros, and the `ESM_19P0G`/`ESM_19P1G` masks.
- Earlier `BIFPLR2_0_PCIE_ESM_CAP_1` through `BIFPLR2_0_PCIE_ESM_CAP_4` definitions are outside this chunk and provide the lower ESM data-rate bitmap sequence.
- The `BIFPLR2_0` address block begins before this range; the corresponding address-block comment and earlier PCIe root-port register groups are not visible here.
- The remainder of `BIFPLR3_0_PCIE_ESM_CAP_3` continues after line 80691, including `ESM_15P7G`, `ESM_15P8G`, `ESM_15P9G`, and all masks for `ESM_14P0G` through `ESM_15P9G`.
- Later `BIFPLR3_0_PCIE_ESM_CAP_4` and subsequent ESM/DLF/16 GT/s/margining/CCIX-style definitions for `BIFPLR3_0` are outside this chunk.
- Register address definitions, base-index values, and any reset/default values are not defined in this slice; they must be resolved from matching offset/default generated headers.
- Semantic meanings of ESM data-rate bits, PCIe capability encodings, margin payloads, equalization presets, DPC trigger reasons, AER clear semantics, and Root Port PIO error handling come from PCIe specifications, AMD hardware documentation, and driver call sites outside this header.
