# Chunk Research: chunk_0c1c1de90f33_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 17067-19487

## Scope

This chunk is a generated-style AMD NBIO 7.7.0 register offset header region. It contains preprocessor constants only: register address macros named `reg...` and their paired `reg..._BASE_IDX` macros. There are no C functions, structs, enums, conditionals, executable statements, or local include directives in this slice.

The chunk covers 2,389 `#define` lines. Every visible `_BASE_IDX` value is `5`, so consumers route these register offsets through base-index slot 5 in the surrounding AMDGPU register access machinery.

## Address Blocks and Register Families

Visible block boundaries:

| Lines | Address block | Base address comment | Macro prefix | Coverage in this chunk |
| --- | --- | --- | --- | --- |
| 17067-17523 | Prior block continues here | Not visible in this chunk | `regBIFPLR3_1_*` | Partial tail of PCIe logical root/config decode registers |
| 17526-18075 | `nbio_pcie1_bifplr4_cfgdecp` | `0x11204000` | `regBIFPLR4_1_*` | Full visible config decode register set |
| 18078-18627 | `nbio_pcie1_bifplr5_cfgdecp` | `0x11205000` | `regBIFPLR5_0_*` | Full visible config decode register set |
| 18630-18795 | `nbio_pcie1_bifp0_pciedir_p` | `0x11240000` | `regBIFP0_1_*` | Full visible PCIe directory/port register set |
| 18798-18963 | `nbio_pcie1_bifp1_pciedir_p` | `0x11241000` | `regBIFP1_1_*` | Full visible PCIe directory/port register set |
| 18966-19131 | `nbio_pcie1_bifp2_pciedir_p` | `0x11242000` | `regBIFP2_1_*` | Full visible PCIe directory/port register set |
| 19134-19299 | `nbio_pcie1_bifp3_pciedir_p` | `0x11243000` | `regBIFP3_1_*` | Full visible PCIe directory/port register set |
| 19302-19467 | `nbio_pcie1_bifp4_pciedir_p` | `0x11244000` | `regBIFP4_1_*` | Full visible PCIe directory/port register set |
| 19470-19487 | `nbio_pcie1_bifp5_pciedir_p` | `0x11245000` | `regBIFP5_*` | Partial beginning of PCIe directory/port register set |

## API Surface

The public API exposed by this chunk is the macro namespace:

- `regBIFPLR3_1_*`, `regBIFPLR4_1_*`, and `regBIFPLR5_0_*` define PCI/PCIe configuration-space style register offsets for bridge/root-port capability areas.
- `regBIFP0_1_*` through `regBIFP4_1_*` define repeated PCIe port-directory registers for five complete port instances.
- `regBIFP5_*` begins a sixth PCIe port-directory instance but only reaches `PCIE_RX_CNTL` inside this chunk.
- Each register macro has a matching `_BASE_IDX` macro, normally used by AMDGPU register helper macros to select the correct MMIO base segment.

The config decode blocks include conventional PCI/PCIe register names such as `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, bridge window registers, PM capability registers, PCIe capability registers, MSI registers, SSID/MSI-map registers, vendor-specific capabilities, VC resources, device serial number, AER registers, secondary PCIe capability registers, ACS, multicast, L1 PM substates, lane equalization, lane margining, CCIX, and 32GT link capability/control/status registers.

The PCIe directory/port blocks include port scratch/control registers, requester ID, lane status, error control, RX control and credits, physical/transaction error injection, NAK counters, link-control state and training registers, width/speed/equalization controls, L1 PM substate controls, clock-gating override, save/restore registers, TX sequence/replay/credit registers, and flow-control registers for VC0 and VC1.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order:

1. The tail of `BIFPLR3_1` config decode macros completes a prior block.
2. `BIFPLR4_1` and `BIFPLR5_0` repeat a large config decode layout at successive register ranges.
3. `BIFP0_1` through `BIFP4_1` repeat the same PCIe port-directory layout at `0x1000`-spaced base-address comments.
4. `BIFP5` starts the next port-directory layout and continues outside the requested range.

Consumers determine behavior entirely by which macro names they select and how their register accessors interpret the offset plus `_BASE_IDX`.

## State and Data Semantics

This header does not allocate or mutate state. It encodes hardware state locations:

- The config decode macros map PCI/PCIe configuration and extended capability state for NBIO PCIe logical root ports.
- Several macros intentionally share the same numeric offset because different fields live in the same DWORD. Examples visible in this pattern include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, `SLOT_CNTL`/`SLOT_STATUS`, and similar capability/control/status pairs.
- Lane-related macros are densely repeated for lanes 0-15. Some equalization-control pairs share offsets because multiple lane fields are packed into the same register.
- Port-directory blocks are repeated with consistent relative offsets, suggesting per-port hardware instances with identical register layouts.

## Dependencies

Visible dependencies are macro-level and naming-contract based:

- AMDGPU/NBIO code must include this header to resolve the `regBIFPLR*` and `regBIFP*` offset names.
- Register access helpers elsewhere must combine these offsets with `_BASE_IDX == 5`.
- Bitfield interpretation is not present here; consumers need the matching mask/shift definitions from related generated headers to read or write fields safely.
- The generated naming scheme is part of the dependency contract. A typo or prefix mismatch would be a compile-time API break for call sites using these exact macro names.

## Risks

- Chunk-boundary incompleteness: line 17067 starts with `regBIFPLR3_1_DEVICE_CNTL2_BASE_IDX` without the paired `regBIFPLR3_1_DEVICE_CNTL2` value line in this chunk, and line 19487 ends inside the `BIFP5` block. Any per-block completeness analysis must merge adjacent chunks.
- Register aliasing is intentional but risky for manual edits. Multiple symbolic names can map to the same offset when fields share a DWORD; deduplicating by numeric value would lose semantic names.
- The `BIFPLR5` config block uses prefix `regBIFPLR5_0_*`, while adjacent config blocks use `regBIFPLR3_1_*` and `regBIFPLR4_1_*`. The `BIFP5` port block also drops the `_1` instance component (`regBIFP5_*` rather than `regBIFP5_1_*`). Consumers must follow the generated names exactly.
- All visible base indices are `5`. If copied into code targeting a different NBIO base index, accesses could silently target the wrong register aperture.
- Because this is a generated offset header, hand-editing individual addresses risks divergence from the authoritative ASIC register database.

## Unresolved Cross-Chunk References

- The beginning of the `BIFPLR3_1` address block, including its address-block comment and early config registers, is before line 17067.
- The value macro paired with the first visible line, `regBIFPLR3_1_DEVICE_CNTL2`, appears immediately before this chunk.
- The rest of `nbio_pcie1_bifp5_pciedir_p` continues after line 19487 and is needed to compare `BIFP5` against the complete `BIFP0_1` through `BIFP4_1` layouts.
- Include guards, file-level generation metadata, and any adjacent address blocks are outside this slice.
