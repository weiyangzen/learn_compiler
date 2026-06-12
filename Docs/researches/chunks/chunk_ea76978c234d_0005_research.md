# Chunk Research: chunk_ea76978c234d_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Line range: 9813-12233

## Scope

This chunk is a middle slice of the generated NBIO 7.7.0 register-offset header. It contains C preprocessor `#define` constants for PCIe/NBIO configuration-space register offsets and their companion `*_BASE_IDX` address-segment selectors.

The range is data-only. It contains no structs, enums, functions, inline helpers, executable statements, or runtime branches. It starts with the `regBIF_CFG_DEV1_EPF0_0_CAP_PTR_BASE_IDX` macro whose offset partner is on line 9812, just before this chunk. It then covers the remainder of `DEV1_EPF0`, full repeated endpoint-function blocks for `DEV1_EPF1`, `DEV2_EPF0`, `DEV2_EPF1`, and `DEV2_EPF2`, the full `BIFPLR0_0` PCIe port/root block, and the beginning of the `BIFPLR1_0` block through `regBIFPLR1_0_PCIE_RP_PIO_PREFIX_LOG0_BASE_IDX`.

Visible address-block comments identify these generated blocks:

- `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, base address `0x10149000`, starting at line 10202.
- `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base address `0x10150000`, starting at line 10450.
- `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, base address `0x10151000`, starting at line 10878.
- `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp`, base address `0x10152000`, starting at line 11126.
- `nbio_pcie0_bifplr0_cfgdecp`, base address `0x11100000`, starting at line 11374.
- `nbio_pcie0_bifplr1_cfgdecp`, base address `0x11101000`, starting at line 11926.

The `DEV1_EPF0` block actually starts before this chunk at line 9768 with base address `0x10148000`; this chunk sees only its later capability and extended-capability registers.

## APIs And Data Defined

- The public API surface is a large set of preprocessor constants named with the `reg` prefix, such as `regBIF_CFG_DEV1_EPF0_0_PCIE_CAP`, `regBIF_CFG_DEV2_EPF0_0_PCIE_ACS_CNTL`, `regBIFPLR0_0_LINK_STATUS_32GT`, and `regBIFPLR1_0_PCIE_DPC_STATUS`.
- Each register offset macro is paired with a `*_BASE_IDX` macro used by AMDGPU register-address helpers. In this chunk all visible base-index values are `5`, matching the NBIO/PCIe config address-space segment used by this generated file.
- The chunk contains 2,397 `#define` directives: 1,198 visible offset macros and 1,199 visible base-index macros. The one extra base-index macro is the `regBIF_CFG_DEV1_EPF0_0_CAP_PTR_BASE_IDX` line at the chunk start; its offset macro is immediately outside this range.
- By prefix, the visible definitions are 387 `DEV1_EPF0` lines, 244 `DEV1_EPF1` lines, 424 `DEV2_EPF0` lines, 244 `DEV2_EPF1` lines, 244 `DEV2_EPF2` lines, 548 `BIFPLR0_0` lines, and 306 `BIFPLR1_0` lines.
- The numeric offsets are generated register selectors, not normal C variables. Examples include `0x120xx`/`0x121xx` for the visible tail of `DEV1_EPF0`, `0x124xx` for `DEV1_EPF1`, `0x140xx`/`0x141xx` for `DEV2_EPF0`, `0x144xx` for `DEV2_EPF1`, `0x148xx` for `DEV2_EPF2`, `0x4000xx`/`0x4001xx` for `BIFPLR0_0`, and `0x4004xx` for `BIFPLR1_0`.

Major visible register families include:

- PCI conventional and endpoint-function config registers: vendor/device IDs, command/status, class/revision, BARs, ROM BAR, interrupt line/pin, capability pointers, bridge/adapter fields, and subsystem identifiers.
- PCIe capability and link control/status registers: device/link capability, control and status pairs, slot/root capability for BIFPLR root-port style blocks, link capability/control/status 2 and 3, lane error status, and lane equalization controls.
- MSI/MSI-X and interrupt-related config capabilities: MSI message address/data/mask/pending views, MSI-X table/PBA fields in endpoint blocks, and root error command/status/source fields in BIFPLR blocks.
- PCIe extended capability registers: vendor-specific, virtual channel, advanced error reporting, power budget, dynamic power allocation, secondary PCIe, ACS, PASID, ARI, L1 PM substates, DPC, RP PIO, ESM/DLF/16GT/32GT adjacent regions depending on the block.
- Lane-level high-speed controls: lane equalization for lanes 0-15, 16GT lane equalization and margining in endpoint blocks, and 32GT link capability/control/status in `BIFPLR0_0`.
- BIFPLR root-port specific blocks: slot/root controls, root AER status, DPC/RP PIO status/mask/severity/sys-error/exception/header-log/prefix-log registers, multicast capability and overlay BAR controls, and L1 PM substate controls.

## Control Flow

There is no direct runtime control flow in this chunk. The definitions affect driver behavior through compile-time macro expansion.

The normal consuming flow is:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` includes `nbio/nbio_7_7_0_offset.h` and the matching `nbio/nbio_7_7_0_sh_mask.h`.
2. AMDGPU helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT` consume generated `reg...` names.
3. The helper layer combines the register offset with the corresponding generated base segment selected by `*_BASE_IDX`.
4. C code then reads, writes, or computes offsets for NBIO/PCIe registers.

The specific macros in this chunk are mostly config-space and root-port register symbols. They may be used by generic PCIe/NBIO setup, diagnostics, register dumps, power-management support, AER/error handling, or feature-specific code that needs the config-space address of an endpoint function or root port. This chunk itself does not decide when any register is touched.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes.
- Its constants are compile-time data that determine which hardware register a later read/write helper targets.
- Consumer-visible state includes PCIe endpoint/root-port configuration, MSI/MSI-X state, BAR windows, PCIe link capability/status, lane equalization and margining state, AER logs and masks, ACS/PASID/ARI controls, DPC/RP PIO state, power-management capability registers, and BIFPLR root-port status.
- Many macro names intentionally share one offset because a 32-bit config dword contains multiple fields or because capability header/list and capability body symbols alias the same dword. Examples include command/status pairs, device control/status pairs, link control/status pairs, MSI message-data aliases, ACS capability/control pairs, PASID capability/control pairs, and DPC status/source aliases.
- The `*_BASE_IDX` value is part of the hardware address contract. A correct offset with the wrong base index would still compile but could access the wrong address segment.

## Dependencies

- Primary in-repo consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c`, which includes this header and the matching mask/shift header.
- Matching field definitions live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`. This chunk only exposes offsets and base selectors; bit-level field meaning depends on that companion header.
- Register access depends on AMDGPU's SOC15 and PCIe-port accessor macros, including `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT`.
- Absolute address construction also depends on generated SOC15 NBIO base-address tables and macro logic outside this header. The offset file alone is not enough to resolve final MMIO addresses.
- Neighbor NBIO generated headers such as `nbio_7_0_offset.h`, `nbio_7_2_0_offset.h`, and `nbio_7_11_0_offset.h` define related ASIC register maps, but these symbols are specific to NBIO 7.7.0 and should not be substituted across ASIC versions without checking the generated map.

## Risks And Invariants

- The strongest invariant is generated-register-map fidelity. A single changed hex value can silently redirect an MMIO or PCIe config access.
- Offset/base-index pairs must remain paired. Chunk-local validation must account for the start-boundary continuation: `regBIF_CFG_DEV1_EPF0_0_CAP_PTR_BASE_IDX` belongs to `regBIF_CFG_DEV1_EPF0_0_CAP_PTR` on line 9812 outside this range.
- The range ends inside the `BIFPLR1_0` block. Later `BIFPLR1_0` registers, including remaining RP PIO prefix logs and following ESM/DLF/16GT registers, continue after line 12233.
- Duplicate offsets are intentional in many places because generated names represent fields, views, or capability subregisters within the same config dword. A duplicate-offset scan must not treat these as errors without field-level context from the mask header.
- Token-pasting consumers require exact macro names. Renaming a prefix, function number, lane number, or suffix can break compilation even if the numeric offset is unchanged.
- The repeated endpoint blocks have similar shapes but different offset ranges. Copying a definition between `DEV1_EPF1`, `DEV2_EPF0`, `DEV2_EPF1`, or `DEV2_EPF2` can compile while targeting the wrong PCI function.
- All visible base indexes are `5`; this regularity is useful, but it also means an accidental wrong value might be hard to spot in review if only nearby formatting is checked.
- Manual edits are high-risk because this file appears generated. Regeneration from the authoritative ASIC register database is safer than hand-maintaining individual constants.

## Unresolved Cross-Chunk References

- The `DEV1_EPF0` block begins before this chunk at line 9768; early conventional config registers and the `regBIF_CFG_DEV1_EPF0_0_CAP_PTR` offset are outside this range.
- The `BIFPLR1_0` block continues after line 12233 with additional RP PIO prefix logs, ESM capability/status/control, data-link feature, and 16GT link/PHY registers.
- The matching `nbio_7_7_0_sh_mask.h` field masks and shifts are outside this chunk, so field semantics and read-modify-write safety cannot be verified here.
- The generated SOC15 NBIO base-address tables and register-access macro definitions are outside this chunk, so final absolute addresses cannot be derived from this slice alone.
- Runtime call sites for most visible config-space symbols are outside the chunk. This report can identify the macro API, but not all driver paths that may consume each individual register.
