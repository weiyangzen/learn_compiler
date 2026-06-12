# Chunk Research: chunk_e1976eb9a9bc_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Line range: 17356-17381

## Scope

This chunk is the tail of the generated NBIO 4.3.0 register offset header. It contains preprocessor constants for PCIe configuration-space offsets under `cfgBIF_CFG_DEV0_EPF3_1_*`, followed by blank lines and the closing `#endif` for `_nbio_4_3_0_OFFSET_HEADER`.

The visible definitions describe offsets for PCIe power-management related extended capability structures for device 0, endpoint function `EPF3_1`. There are no functions, structs, enums, inline helpers, executable statements, or local comments in this range.

## APIs And Data Defined

The chunk exports the following compile-time macro API:

- Power Budgeting capability tail: `cfgBIF_CFG_DEV0_EPF3_1_PCIE_PWR_BUDGET_CAP` at `0x024c`.
- Dynamic Power Allocation capability: `PCIE_DPA_ENH_CAP_LIST`, `PCIE_DPA_CAP`, `PCIE_DPA_LATENCY_INDICATOR`, `PCIE_DPA_STATUS`, `PCIE_DPA_CNTL`, and `PCIE_DPA_SUBSTATE_PWR_ALLOC_0` through `_7`, covering offsets `0x0250` through `0x0267`.
- Access Control Services capability: `PCIE_ACS_ENH_CAP_LIST`, `PCIE_ACS_CAP`, and `PCIE_ACS_CNTL` at offsets `0x02a0`, `0x02a4`, and `0x02a6`.
- PASID capability: `PCIE_PASID_ENH_CAP_LIST`, `PCIE_PASID_CAP`, and `PCIE_PASID_CNTL` at offsets `0x02d0`, `0x02d4`, and `0x02d6`.
- ARI capability: `PCIE_ARI_ENH_CAP_LIST`, `PCIE_ARI_CAP`, and `PCIE_ARI_CNTL` at offsets `0x0328`, `0x032c`, and `0x032e`.

These are offset constants only. They do not provide field masks, default values, base-index macros, or access helpers. The mixed offset spacing is meaningful: some entries advance by dwords, while control/status and substate allocation entries use compact halfword or byte-style config-space offsets.

## Control Flow

There is no runtime control flow in this chunk. The only preprocessor control-flow element is the closing `#endif`, which terminates the include guard opened near the top of the header.

Typical consumer flow is indirect:

1. An AMDGPU source file includes `nbio/nbio_4_3_0_offset.h`.
2. Code uses selected `reg...` or `cfg...` macros as register or PCIe configuration-space offsets.
3. Register access helpers combine those offsets with the appropriate NBIO access path and hardware base selection.

This specific range does not define branching behavior or sequencing. Any runtime ordering requirements for reading or writing PCIe power-budgeting, DPA, ACS, PASID, or ARI capability registers live in consuming code and hardware documentation, not in this header.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes. Its constants identify hardware-visible PCIe configuration-space locations:

- DPA and Power Budgeting entries describe power-management capability structures that may be read by driver code, firmware-facing code, or diagnostic tools.
- ACS, PASID, and ARI entries describe PCIe extended capabilities related to transaction isolation/routing, process address space identifiers, and alternative routing interpretation.
- The final `#endif` preserves the one-definition behavior of the header by closing the include guard.

Incorrect values would not corrupt local C memory by themselves, but they could cause consumers to read or write the wrong PCIe configuration register for this NBIO generation and endpoint-function instance.

## Dependencies

- The header include guard `_nbio_4_3_0_OFFSET_HEADER` is opened earlier in the same file and closed at line 17381.
- In-tree include sites found for this header include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v4_3.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_0_ppt.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_7_ppt.c`, and DC resource files under `display/dc/resource/dcn32*`.
- This offset header is paired with other generated NBIO 4.3.0 headers, especially mask/default headers when consumers need bitfield layout or reset values. This chunk alone only names offsets.
- The macro names are part of a generated AMD register-header contract. Consumers may rely on exact spelling, including `cfgBIF_CFG_DEV0_EPF3_1` and the PCIe capability suffixes.
- A search of the AMDGPU subtree did not find direct references to the exact tail macros in this chunk outside the defining header. That suggests this part of the macro API may be available for generated-table completeness, future consumers, diagnostics, or out-of-tree code.

## Risks And Invariants

- Numeric fidelity is the key invariant. These constants represent PCIe config-space offsets for one specific NBIO generation and function instance; changing a value can silently redirect accesses.
- Macro spelling is also an API. Renaming a macro can break token-pasting, generated tables, or external code even if the numeric value remains correct.
- The offset width and alignment pattern must be preserved. Entries such as `PCIE_DPA_CNTL` at `0x025e`, `PCIE_DPA_SUBSTATE_PWR_ALLOC_*` at `0x0260` through `0x0267`, `PCIE_ACS_CNTL` at `0x02a6`, `PCIE_PASID_CNTL` at `0x02d6`, and `PCIE_ARI_CNTL` at `0x032e` are not all dword-aligned.
- The line range ends the whole file. Accidentally deleting or moving the closing `#endif` would break repeated inclusion safety for the entire `nbio_4_3_0_offset.h` header.
- Because this is generated-style hardware contract data, manual edits risk divergence from AMD's authoritative register database and from sibling ASIC-generation headers.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk define earlier members of the same `cfgBIF_CFG_DEV0_EPF3_1` PCIe capability block, including BAR, Power Budgeting list/data/select, and the start of the Power Budgeting capability.
- The include guard opening, license, address-block headings, and all earlier NBIO register/config offset families are outside this chunk.
- Field masks, reset defaults, and any semantic interpretation for the DPA, ACS, PASID, and ARI register contents are outside this chunk, likely in sibling generated headers or PCIe specification knowledge.
- The runtime accessors that would translate these offsets into actual MMIO/config-space operations are outside this header.
- No following chunk exists within this source file after line 17381; this chunk closes the header.
