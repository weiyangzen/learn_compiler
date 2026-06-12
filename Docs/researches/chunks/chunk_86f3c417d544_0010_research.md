# Chunk Research: chunk_86f3c417d544_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 21887-24233

## Scope

This chunk is a generated NBIO 7.2.0 register-offset header slice for PCIe BIFPLR configuration decode blocks. It is data-only preprocessor content: no functions, structs, enums, inline helpers, or executable C statements are defined here.

The range starts inside the `regBIFPLR1_1` block, at lane margining status/control macros, then covers complete address blocks for:

- `nbio_pcie0_bifplr2_cfgdecp`, base address `0xfffe0000b000`, macros `regBIFPLR2_1_*`.
- `nbio_pcie0_bifplr3_cfgdecp`, base address `0xfffe0000c000`, macros `regBIFPLR3_1_*`.
- `nbio_pcie0_bifplr4_cfgdecp`, base address `0xfffe0000d000`, macros `regBIFPLR4_1_*`.
- `nbio_pcie0_bifplr5_cfgdecp`, base address `0xfffe0000e000`, macros `regBIFPLR5_1_*`.

It ends at the beginning of `nbio_pcie0_bifplr6_cfgdecp`, base address `0xfffe0000f000`, after the first PCI configuration header aliases through `regBIFPLR6_1_CACHE_LINE_BASE_IDX`.

## APIs And Data Defined

The public API surface is the set of `#define` constants named `regBIFPLR<n>_1_<REGISTER>` and paired `regBIFPLR<n>_1_<REGISTER>_BASE_IDX` constants. Register macros hold encoded register offsets such as `0x3fff7bfc2c00` for `regBIFPLR2_1_VENDOR_ID`; paired base-index macros are all `5` in this range.

The chunk contains 2,327 visible `#define` lines: 1,163 register-address macros and 1,164 `*_BASE_IDX` macros. The one extra base-index macro is caused by the line range starting at `regBIFPLR1_1_LANE_3_MARGINING_LANE_STATUS_BASE_IDX`, whose register macro is in the previous chunk.

Visible macro groups include:

- Tail of `BIFPLR1_1`: lane 4-15 PCIe margining lane control/status, CCIX capability/header/ESM registers, 20 GT/s and 25 GT/s ESM equalization controls, and CCIX transfer capability/control.
- Complete `BIFPLR2_1` through `BIFPLR5_1` blocks, each with 272 register macros plus 272 base-index macros.
- Beginning of `BIFPLR6_1`: PCI config header aliases for vendor/device ID, command/status, revision/programming/class fields, cache line, latency, header, and BIST.

Each complete `BIFPLR2_1` through `BIFPLR5_1` block repeats the same register-family shape with a different encoded address window. The first and last register macros are:

- `BIFPLR2_1`: `regBIFPLR2_1_VENDOR_ID 0x3fff7bfc2c00` through `regBIFPLR2_1_PCIE_CCIX_TRANS_CNTL 0x3fff7bfc2d32`.
- `BIFPLR3_1`: `regBIFPLR3_1_VENDOR_ID 0x3fff7bfc3000` through `regBIFPLR3_1_PCIE_CCIX_TRANS_CNTL 0x3fff7bfc3132`.
- `BIFPLR4_1`: `regBIFPLR4_1_VENDOR_ID 0x3fff7bfc3400` through `regBIFPLR4_1_PCIE_CCIX_TRANS_CNTL 0x3fff7bfc3532`.
- `BIFPLR5_1`: `regBIFPLR5_1_VENDOR_ID 0x3fff7bfc3800` through `regBIFPLR5_1_PCIE_CCIX_TRANS_CNTL 0x3fff7bfc3932`.

Register families in each full block cover standard and extended PCIe bridge configuration space: vendor/device/class/header fields, bridge bus/window registers, interrupt and bridge control aliases, vendor/PMI/PCIe/MSI/SSID capabilities, vendor-specific enhanced capabilities, virtual channel resources, device serial number, AER status/mask/severity/logging registers, secondary PCIe capability lane equalization controls, ACS, multicast, L1 PM substates, DPC and RP PIO diagnostics, ESM, data link feature, 16 GT/s PHY capability/equalization, margining, CCIX, and 20/25 GT/s ESM equalization controls.

Several symbols intentionally share the same encoded address because they name fields or subregisters within the same PCI configuration dword. Examples visible in the complete blocks include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, class-code fields at the same revision/class dword, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, lane-pair or lane-quartet equalization controls, and margining lane control/status pairs.

## Control Flow

There is no runtime control flow in this chunk. These macros affect driver behavior only when included by C files and consumed by register access helpers or register-table macros.

The typical consuming flow is:

1. A source file includes `nbio/nbio_7_2_0_offset.h` with the matching NBIO 7.2.0 shift/mask header.
2. Code references a symbolic macro such as `regBIFPLR2_1_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` and its `*_BASE_IDX` partner.
3. AMDGPU register helpers combine the encoded offset and base index with the device's register aperture/base-address machinery.
4. The resulting MMIO/config-space access reads or programs NBIO/PCIe bridge state.

Because this is an address map, bad data here changes downstream control indirectly: a wrong offset or base index can make otherwise correct NBIO logic read the wrong PCIe capability, poll the wrong status field, mask/report the wrong AER or DPC condition, or write training/margining/equalization controls for the wrong port.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It defines compile-time constants used to address hardware state.

Hardware state reachable through consumers includes PCIe bridge identification and class information, command/status bits, bus and memory window configuration, power-management state, MSI/MSI mapping data, virtual channel resources, AER error state and header logs, lane equalization state, ACS/multicast controls, L1 PM substates, DPC/RP PIO status, ESM state, data link feature registers, margining controls/status, CCIX capability/control state, and 20/25 GT/s ESM lane equalization controls.

The `*_BASE_IDX` value is part of the addressing contract. Every visible base-index macro in this range is `5`, so consumers must preserve the pairing between each `regBIFPLR*_1_*` offset and its base-index macro rather than assuming the numeric address is sufficient on its own.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` includes `nbio/nbio_7_2_0_offset.h` for NBIO 7.2 register access.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c` also includes this offset header, so display resource setup may depend on some NBIO register constants.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`; this chunk provides offsets only, not bit masks or shifts.
- Register access depends on AMDGPU/NBIO register helper macros and base-address tables outside this header. This chunk names base index `5`, but does not define what segment index `5` resolves to at runtime.
- Neighbor generated NBIO headers such as `nbio_7_0_offset.h`, `nbio_7_7_0_offset.h`, `nbio_7_9_0_offset.h`, and `nbio_7_11_0_offset.h` are related ASIC register maps but are not interchangeable with the NBIO 7.2.0 contract.

## Risks And Invariants

- Exact generated-register-map fidelity is the main invariant. Small numeric changes can silently redirect PCIe/NBIO MMIO or config-space accesses.
- Offset/base-index pairs must stay synchronized. Token-pasting consumers often require both `reg...` and `reg..._BASE_IDX` names to exist with exact spelling.
- Shared encoded addresses are usually intentional PCI config aliases or packed lane-control dwords. Duplicate-value checks must account for these aliases.
- The complete `BIFPLR2_1` through `BIFPLR5_1` blocks are highly regular and differ mostly by address window. Copy/paste or generator drift in one instance would compile cleanly while targeting a different PCIe bridge/port.
- Lane equalization macros intentionally pack multiple lanes into one dword: 16 GT/s and 20/25 GT/s ESM controls group lanes in sets of four, while the secondary PCIe lane equalization controls group pairs. Consumers must not infer one unique dword per lane.
- Margining lane control and status macros share the same address per lane. Access semantics require the matching shift/mask definitions from the companion header.
- This line range is not a standalone header. It omits the include guard, earlier `BIFPLR1_1` definitions, most of `BIFPLR6_1`, later address blocks, and the closing `#endif`.

## Unresolved Cross-Chunk References

- The register macro for `regBIFPLR1_1_LANE_3_MARGINING_LANE_STATUS_BASE_IDX` is in the previous chunk. This range starts with the base-index line only.
- Earlier `BIFPLR1_1` PCIe config, capability, AER, DPC, ESM, 16 GT/s equalization, and lane 0-3 margining definitions are outside this chunk.
- The rest of `BIFPLR6_1` after `regBIFPLR6_1_CACHE_LINE_BASE_IDX` is in the next chunk, beginning with `LATENCY`, `HEADER`, `BIST`, bridge window registers, capabilities, and later PCIe extended capabilities.
- Field-level meaning for every register requires `nbio_7_2_0_sh_mask.h`, which is outside this chunk.
- The generated source database for these addresses is not visible here, so the authoritative reason for address gaps and aliases must be inferred from PCIe capability layout and neighboring generated blocks.
