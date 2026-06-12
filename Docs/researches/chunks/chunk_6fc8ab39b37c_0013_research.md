# Chunk Research: chunk_6fc8ab39b37c_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Line range: 28927-31273

## Scope

This chunk is a middle slice of the generated NBIO 7.2.0 register-offset header. It contains preprocessor constants for PCIe/BIF configuration-space registers under `nbio_nbif0_bif_cfg_*` address blocks. The range is data-only C preprocessor content: no functions, structs, enums, inline helpers, conditionals, or executable statements are defined here.

The requested range starts inside the `DEV0_EPF6_1` block, immediately after the `regBIF_CFG_DEV0_EPF6_1_MSI_MSG_ADDR_LO` offset macro from the previous chunk. It then includes complete visible blocks for `DEV0_EPF7_1`, `DEV1_EPF0_1`, `DEV1_EPF1_1`, and `DEV2_EPF0_1`, and ends inside the `DEV2_EPF1_1` block at `regBIF_CFG_DEV2_EPF1_1_PCIE_TLP_PREFIX_LOG3_BASE_IDX`.

Visible address-block comments identify these block starts:

- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, base address `0xfffe12107000`, lines 29206-29587.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, base address `0xfffe12300000`, lines 29588-30155.
- `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, base address `0xfffe12301000`, lines 30156-30537.
- `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base address `0xfffe12500000`, lines 30538-31105.
- `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp`, base address `0xfffe12501000`, starts at line 31106 and continues past this chunk.

## APIs And Data Defined

- The public macro surface consists of `#define` constants named `regBIF_CFG_DEV*_EPF*_1_*` and matching `regBIF_CFG_DEV*_EPF*_1_*_BASE_IDX` constants.
- Non-`BASE_IDX` macros hold generated NBIO register offsets, using large hexadecimal values such as `0x3fff80801c00`, `0x3fff80880000`, `0x3fff80880400`, `0x3fff80900000`, and `0x3fff80900400`.
- Every visible `*_BASE_IDX` macro in this chunk has value `5`, selecting the same generated register base segment for these NBIO/BIF configuration-space offsets.
- The chunk has 2,327 visible `#define` lines: 1,163 offset macros and 1,164 `BASE_IDX` macros. The one extra base-index macro is caused by the chunk beginning with `regBIF_CFG_DEV0_EPF6_1_MSI_MSG_ADDR_LO_BASE_IDX` while the matching offset macro is before line 28927.
- Visible prefix counts are: 277 macros for the trailing `DEV0_EPF6_1` fragment, 378 for `DEV0_EPF7_1`, 564 for `DEV1_EPF0_1`, 378 for `DEV1_EPF1_1`, 564 for `DEV2_EPF0_1`, and 166 for the initial `DEV2_EPF1_1` fragment.

Major register families visible in these blocks include:

- Standard PCI configuration header fields: vendor/device IDs, command/status, revision/class fields, cache/latency/header/BIST, BARs, cardbus pointer, subsystem/adapter ID, ROM BAR, capability pointer, interrupt line/pin, and min/max latency fields.
- Power-management and PCIe capability fields: PMI capability/status, SBRN/FLADJ/DBESL, PCIe capability list and capability/control/status registers, device/link capability and control/status registers, and secondary capability/control/status fields.
- MSI and MSI-X capability fields: MSI control, message address/data/mask/pending registers, 64-bit variants, MSI-X control, table, and pending-bit-array registers.
- PCIe extended capability groups: vendor-specific, advanced error reporting, BAR capability/control, power budgeting, dynamic power allocation, ACS, PASID, ARI, and TPH requester capability and steering table entries.
- EPF0-only extensions in the complete `DEV1_EPF0_1` and `DEV2_EPF0_1` blocks: virtual-channel capability/resource registers, lane error status, lane equalization controls, 16GT lane equalization controls, PCIe margining capability, port margining status, and per-lane margining control/status for lanes 0-15.

Many macro names intentionally share the same offset because they describe different fields within the same dword. Examples include vendor ID/device ID at the same offset, command/status at the same offset, multiple revision/class bytes at the same offset, control/status pairs such as `DEVICE_CNTL`/`DEVICE_STATUS`, and TPH steering-table entries where two symbolic entries share one dword.

## Control Flow

There is no runtime control flow in this chunk. It contributes compile-time constants that later NBIO and PCIe code can use to form MMIO or indirect-register accesses.

The typical consuming flow is:

1. AMDGPU/NBIO code includes `nbio_7_2_0_offset.h` together with matching shift/mask definitions for NBIO 7.2.0.
2. Register-access helper macros token-paste or reference a symbolic `regBIF_CFG_*` name and its `*_BASE_IDX` companion.
3. The helper combines the offset with base segment index `5` or an ASIC-specific register-base table.
4. The resulting address is used to read or write PCIe/NBIO configuration registers for endpoint functions and devices.

This chunk therefore affects behavior indirectly. A wrong macro value can make later initialization, PCIe capability handling, error reporting, virtualization, lane equalization, or margining code touch the wrong hardware register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants are compile-time data used by consumers to derive NBIO register addresses.
- Hardware state affected by consumers includes endpoint-function PCI configuration space, BAR visibility/control, MSI/MSI-X state, PCIe power-management capability state, advanced error reporting logs and masks, ACS/PASID/ARI capability controls, TPH requester state, virtual-channel resources, lane equalization state, and PCIe margining control/status state.
- The repeated `*_BASE_IDX 5` values are part of address calculation. Keeping the offset but changing the base index would redirect all access through a different generated segment.
- Some offsets are aliases by design. Consumers need field masks from companion headers to update only the intended bitfields within shared dwords.

## Dependencies

- This header is generated ASIC register-map input for AMDGPU NBIO support. It depends on the surrounding include guard and neighboring generated definitions elsewhere in `nbio_7_2_0_offset.h`.
- Field-level interpretation depends on the matching NBIO 7.2.0 shift/mask header, typically `nbio_7_2_0_sh_mask.h`, which is outside this chunk.
- Runtime users depend on AMDGPU register access helpers and NBIO IP code that know how to combine `reg*` offsets with `*_BASE_IDX` values and generated base-address data.
- The visible `BIF_CFG_DEV*_EPF*_1` blocks are tightly related to adjacent chunks defining earlier `DEV0_EPF*` blocks and the continuation of `DEV2_EPF1_1` after line 31273.
- The exact ASIC source database or generator that produced these offsets is not visible in this range, so comments and numeric constants are treated as generated ground truth.

## Risks And Invariants

- Generated-register-map fidelity is the main invariant. Editing a single offset or base index can silently redirect low-level PCIe/NBIO accesses.
- Offset and `BASE_IDX` macros must stay paired for token-pasting consumers. This chunk begins with a base-index macro whose offset macro is in the previous chunk, so chunk-local pair checks need cross-boundary awareness.
- Exact macro spelling is an API contract. Renaming `DEV`, `EPF`, capability, lane, or suffix components would break compile-time references even if the numeric address is unchanged.
- Duplicate offsets are expected because multiple symbolic fields share one dword. Duplicate-value linting must distinguish aliases from accidental copy/paste errors.
- EPF0 blocks have a larger shape than EPF1/EPF7-style blocks in this range. `DEV1_EPF0_1` and `DEV2_EPF0_1` include virtual-channel, lane equalization, and margining definitions that are not present in the complete `DEV0_EPF7_1` and `DEV1_EPF1_1` blocks shown here.
- The chunk ends inside `DEV2_EPF1_1`, before later BAR, power-budget, DPA, ACS, PASID, ARI, TPH steering-table, and any later capability definitions that likely mirror earlier EPF1-style blocks. Treating line 31273 as a complete block boundary would lose those definitions.
- The `base address` comments and `regBIF_CFG_*` numeric values are related but not trivially identical; consumers should rely on the generated access scheme rather than recomputing addresses manually from comments.

## Unresolved Cross-Chunk References

- The `DEV0_EPF6_1` block starts before line 28927; the offset macro for the first visible base-index pair is outside this requested range.
- The `DEV2_EPF1_1` block continues after line 31273; this chunk ends after the TLP prefix log registers and before the rest of that endpoint-function capability map.
- Earlier and later chunks are needed to confirm whether all `DEV*_EPF*_1` blocks follow the same generated stride and whether EPF0-only VC/lane/margining sections appear for other devices.
- Field masks, shifts, and access semantics for the registers named here are outside this offset-only chunk.
- Runtime call sites that read or write these offsets are outside the requested range, so exact consumers and sequencing cannot be confirmed from this chunk alone.
