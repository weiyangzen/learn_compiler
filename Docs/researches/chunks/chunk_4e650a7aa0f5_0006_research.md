# Chunk Research: chunk_4e650a7aa0f5_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 12234-14651

## Scope

This chunk is a middle slice of the generated AMD NBIO 7.7.0 register-offset header. It contains only C preprocessor `#define` data for PCIe/NBIO register offsets and their matching `*_BASE_IDX` selectors; there are no functions, structs, enums, inline helpers, include directives, or executable statements in this range.

The range starts inside the `BIFPLR1_0` PCIe root-port-like configuration register block, then contains complete `BIFPLR2_0`, `BIFPLR3_0`, and `BIFPLR4_0` configuration-decode blocks. It then transitions into PCIe direct-port blocks for `BIFP0_0`, `BIFP1_0`, and `BIFP2_0`, and ends at the beginning of the `BIFP3_0` direct-port block after `regBIFP3_0_PCIE_ERR_CNTL_BASE_IDX`.

Visible address-block comments identify:

- `nbio_pcie0_bifplr2_cfgdecp`, base address `0x11102000`.
- `nbio_pcie0_bifplr3_cfgdecp`, base address `0x11103000`.
- `nbio_pcie0_bifplr4_cfgdecp`, base address `0x11104000`.
- `nbio_pcie0_bifp0_pciedir_p`, base address `0x11140000`.
- `nbio_pcie0_bifp1_pciedir_p`, base address `0x11141000`.
- `nbio_pcie0_bifp2_pciedir_p`, base address `0x11142000`.
- `nbio_pcie0_bifp3_pciedir_p`, base address `0x11143000`.

## APIs And Data Defined

The public API surface is the generated macro namespace consumed by AMDGPU register helpers:

- `regBIFPLR1_0_*`, continuing a block that began in the previous chunk. This visible tail covers PIO prefix logs, ESM capability/status/control registers, Data Link Feature registers, 16GT/32GT capability and link controls, per-lane 16GT equalization controls, lane margining controls/status, CCIX/ESM registers, and ESM per-lane 20GT/25GT equalization controls.
- `regBIFPLR2_0_*`, `regBIFPLR3_0_*`, and `regBIFPLR4_0_*`, each defining a full repeated PCI config-space style register map: standard vendor/device/header/bridge fields, PM/PCIe/MSI/SSID/vendor-specific/VC/device-serial/AER/secondary/ACS/multicast/DPC/ESM/DLF/16GT/margining/CCIX/ESM/32GT capability registers.
- `regBIFP0_0_*`, `regBIFP1_0_*`, and `regBIFP2_0_*`, each defining a repeated direct PCIe port register set: reserved/scratch/port control, requester ID, lane status, error control, RX controls and credits, error injection, NAK counter, link-control/training/speed/state registers, strap registers, L1 PM substates, ECC, link-control extensions, TX sequence/replay/credit/flow-control registers, and VC1 flow-control registers.
- `regBIFP3_0_*`, only the start of the direct-port block in this chunk: reserved, scratch, port control, requester ID, lane status, and error control.

Every visible offset macro has a matching `*_BASE_IDX` macro in this chunk, and all visible base-index values are `5`, matching the NBIO SOC15 base-index convention. The range contains 2,390 `#define` directives: 1,195 offset macros and 1,195 base-index macros. By visible prefix, the non-base offset macro counts are 121 for `BIFPLR1_0`, 274 each for `BIFPLR2_0` through `BIFPLR4_0`, 82 each for `BIFP0_0` through `BIFP2_0`, and 6 for the partial `BIFP3_0` start.

Many symbolic registers intentionally share one dword offset because PCI configuration fields are packed or aliased. Examples visible here include vendor/device ID pairs, command/status pairs, revision/program/subclass/base-class fields, control/status pairs, MSI or capability-list aliases, per-lane equalization groups, margining control/status pairs, and CCIX or ESM header/capability aliases. These duplicate offsets are part of the generated hardware contract, not automatically conflicts.

## Control Flow

There is no runtime control flow in the chunk. It affects execution only through macro expansion in consumer code.

The normal consuming flow is:

1. NBIO 7.7 code includes `nbio_7_7_0_offset.h` and the companion `nbio_7_7_0_sh_mask.h`.
2. Register helper macros paste a symbolic register name into a `reg...` macro and, where needed, the corresponding `reg..._BASE_IDX` macro.
3. SOC15 helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and PCIe-port access helpers combine the generated offset and base index with runtime ASIC base-address data.
4. Field helpers from the shift/mask header construct or decode bitfields for the final MMIO or PCIe-port access.

Within this file, ordering is data-structural rather than procedural: the chunk completes a previous `BIFPLR1_0` block, repeats equivalent `BIFPLR` layouts at higher offset windows, switches to direct-port `BIFP` layouts at the `0x410000` range, and stops mid-`BIFP3_0`.

## State And Data Effects

The chunk does not mutate C state by itself. Its constants are compile-time data that can direct runtime hardware accesses when used by AMDGPU code.

Hardware state reachable through these macros includes PCIe capability state, bridge/window configuration, MSI and MSI-map state, virtual-channel resources, AER status/mask/log registers, ACS/multicast/DPC state, data-link feature state, link speed/control/status for 16GT and 32GT modes, margining and lane equalization controls, CCIX/ESM state, direct PCIe port RX/TX credit and replay state, link-training state, strap-derived settings, L1 PM substate controls, BCH ECC control, and flow-control advertisement/status registers.

The `*_BASE_IDX` selector is part of the address state contract. A correct offset paired with an incorrect base index can still compile but address the wrong SOC15 segment. Conversely, consumers that hard-code direct offsets without the paired base-index convention risk diverging from generated NBIO addressing.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes this offset header together with `nbio_7_7_0_sh_mask.h`. That C file uses the same generated macro family with SOC15 and PCIe-port helpers for NBIO 7.7 hardware access, even though the specific `BIFPLR*` and `BIFP*` macros in this chunk are not directly referenced by simple in-tree text search.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h` is the companion dependency for field shifts and masks. This chunk only gives register offsets and base indices.
- AMDGPU SOC15 register infrastructure provides the runtime base-address table and helper macros that interpret `reg...` offsets and `*_BASE_IDX` values.
- The visible block structure depends on earlier and later portions of the same generated header for include guards, preceding `BIFPLR1_0` definitions, subsequent `BIFP3_0` definitions, and the closing header guard.
- Neighbor generated NBIO offset headers, such as `nbio_7_2_0_offset.h`, `nbio_7_9_0_offset.h`, and `nbio_7_11_0_offset.h`, expose similar register families for other ASIC revisions, but the numeric offsets and visible block inventory must be treated as NBIO 7.7.0-specific here.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single changed offset or base index can silently redirect MMIO or PCIe config access while preserving successful compilation.
- Repeated `BIFPLR2_0`, `BIFPLR3_0`, and `BIFPLR4_0` layouts are highly regular, but their prefixes and offset windows distinguish different hardware instances. Copying a macro from the wrong instance can target a neighboring port/config block.
- Duplicate offsets must be reviewed with PCI packed-field semantics in mind. Removing or "deduplicating" aliases such as control/status, capability/header, or lane-group names would break consumers that use symbolic register identities.
- The visible `BIFP0_0` through `BIFP2_0` direct-port blocks have identical macro counts in this range, while `BIFP3_0` is truncated by the chunk boundary. Any merged per-file report must avoid interpreting the visible `BIFP3_0` subset as a complete port definition.
- These definitions are generated hardware-description data. Manual edits are risky unless backed by AMD's authoritative register source or a documented hardware erratum.
- Because the macros are untyped preprocessor constants, the compiler cannot distinguish a root-port config macro from a direct-port macro if both are passed to the same helper shape.

## Unresolved Cross-Chunk References

- Lines before 12234 contain the header license/include guard and earlier NBIO, RCC, BIF, and the beginning of the `BIFPLR1_0` block. The meaning of the chunk's first `BIFPLR1_0` definitions depends on that preceding block context.
- Lines after 14651 continue `BIFP3_0` from `regBIFP3_0_PCIE_RX_CNTL` onward and likely include later direct-port/register blocks plus the closing `#endif`.
- Field-level semantics for every offset in this chunk require `nbio_7_7_0_sh_mask.h`; shifts, masks, reset values, and bit meanings are outside this offset-only chunk.
- Runtime use sites are outside this header. NBIO 7.7 initialization, PCIe-port access, link management, RAS/error handling, and debug paths determine which of these offsets are actively touched on a given ASIC.
- The generator input that explains address-block ordering, repeated-port topology, and intentional gaps or aliases is not visible in this chunk.
