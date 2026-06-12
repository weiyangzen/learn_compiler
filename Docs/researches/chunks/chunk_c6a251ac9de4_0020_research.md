# Chunk Research: chunk_c6a251ac9de4_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 46753-49214

## Scope

This chunk is a generated-style AMD NBIO 7.11.0 register field mask header slice. It contains C preprocessor constants only: no executable code, functions, structs, enums, storage definitions, includes, or include-guard boundaries are visible inside the requested range.

The range defines 2,135 `#define` entries across 319 visible register comment groups: 1,070 `__SHIFT` macros and 1,065 `_MASK` macros. The mismatch is caused by chunk boundaries. The chunk starts inside `BIF_CFG_DEV2_EPF3_0_PCIE_PWR_BUDGET_ENH_CAP_LIST`, after two shift definitions already appeared in the previous chunk, and ends inside `BIF_CFG_DEV2_EPF6_0_LINK_CNTL`, before the remaining shifts and masks.

The macro naming convention is the standard generated AMD register-header API:

- `REGISTER__FIELD__SHIFT` gives a field's least-significant bit position.
- `REGISTER__FIELD_MASK` gives the raw packed mask for that field.
- `// addressBlock:` and `//REGISTER` comments group macros by generated hardware register block, but do not emit symbols.

## APIs And Macro Surface

This chunk exports compile-time field metadata for NBIO/NBIF PCIe configuration-space blocks under `BIF_CFG_DEV2_*`.

Visible regions are:

- EPF3 tail: `BIF_CFG_DEV2_EPF3_0_*` from the trailing `PCIE_PWR_BUDGET_ENH_CAP_LIST` fields through power budget, Dynamic Power Allocation, Access Control Services, PASID, Alternative Routing-ID Interpretation, and Readiness Time Reporting data fields.
- EPF4 full address block: line 46931 introduces `addressBlock: nbio_nbif0_bif_cfg_dev2_epf4_bifcfgdecp`. The block covers standard PCI config header fields, PCI/PCIe capabilities, MSI/MSI-X, SATA capability registers, vendor-specific extended capability registers, Advanced Error Reporting, Resizable BAR fields, power budget, DPA, ACS, PASID, ARI, and RTR.
- EPF5 full address block: line 47940 introduces `addressBlock: nbio_nbif0_bif_cfg_dev2_epf5_bifcfgdecp`. It mirrors the EPF4 PCI/PCIe, interrupt, SATA, vendor-specific, AER, BAR, power-management, DPA, ACS, PASID, ARI, and RTR macro families, with all symbols prefixed `BIF_CFG_DEV2_EPF5_0_`.
- EPF6 beginning: line 48936 introduces `addressBlock: nbio_nbif0_bif_cfg_dev2_epf6_bifcfgdecp`. This chunk covers EPF6 standard PCI identity/header/BAR/capability-pointer fields, PM capability/status fields, PCIe capability, device capability/control/status, link capability, and only the first seven link-control shift fields.

Important field groups visible in the chunk include:

- Standard PCI config fields: vendor ID, device ID, command bits, status bits, revision/class bytes, cache line, latency, header type, BIST, BAR1-BAR6, subsystem IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCI command/status controls: I/O access, memory access, bus mastering, special cycles, memory-write-invalidate, palette snoop, parity error response, SERR, interrupt disable, detected parity, DEVSEL timing, signaled/received aborts, master data parity error, and interrupt status.
- Power management fields: PM capability list, PM version, PME clock/support, immediate-readiness/no-soft-reset indicators, D1/D2 support, power state, PME enable/status, data select/scale, bus-power enable, and PMI data.
- PCIe capability fields: PCIe capability list, device type, slot implemented, interrupt message number, function-level reset capability/control, error enables, relaxed ordering, max payload/read request size, extended tags, no-snoop, transaction-pending, link speed/width, ASPM/PM support, link retraining/disable, common clock, extended sync, and link bandwidth interrupt/status fields where visible.
- Device/link second capability fields for EPF4 and EPF5: completion-timeout support/control, ARI forwarding, atomic operation routing/completer support, LTR, TPH, OBFF, emergency power reduction, 10-bit tag support, lower-sk-p ordered-set controls, equalization/preset fields, selectable de-emphasis, DRS, and retimer presence.
- Interrupt capability fields: MSI capability list/control, 64-bit message address/data, per-vector mask and pending bits, MSI-X capability list/control, MSI-X table BIR/offset, and PBA BIR/offset.
- SATA capability fields: SATA capability revision/identifier, BAR location/offset, IDP index and data registers.
- Extended capability fields: vendor-specific extended capability header and data words, AER uncorrectable/correctable error status/mask/severity fields, AER capability/control fields, header logs, TLP prefix logs, Resizable BAR capability/control for BAR1-BAR6, power budget entries, DPA substate allocation, ACS capability/control, PASID capability/control, ARI capability/control, and RTR data.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor definitions influence executable code only when included by AMDGPU sources that use the constants to construct, mask, or decode hardware register values.

The intended consumer pattern is:

1. A source file includes `nbio_7_11_0_sh_mask.h` together with the matching `nbio_7_11_0_offset.h`.
2. Driver code selects a `regBIF_CFG_DEV2_EPF*_0_*` offset from the offset header.
3. Code applies a field macro through AMDGPU helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or direct mask/shift operations.
4. The resulting value is read from or written to NBIO/NBIF PCIe configuration registers through SOC15, PCIE-port, or related register-access paths.

The chunk itself expresses hardware layout, not policy. Ordering rules for PCIe capability programming, error clearing, interrupt setup, link retraining, power management, and reset timing live outside this header.

## State And Data Effects

This header slice defines no mutable in-memory state and performs no I/O. The represented state is hardware state in PCIe endpoint-function configuration space for NBIO device 2, endpoint functions 3 through 6.

State domains encoded by these masks include:

- PCI enumerability and access control through command/status, class/header, BAR, ROM, subsystem, interrupt, and capability-pointer registers.
- Interrupt delivery configuration through MSI and MSI-X enable, message count, address/data, mask, pending, table, and PBA fields.
- Link and device behavior through max payload/read request size, error-reporting enables, FLR initiation, link disable/retrain, ASPM/PM controls, negotiated width/speed, link bandwidth events, and second-generation link controls.
- Power-related state through PM capability/status/control, power budget data, DPA substate capability/status/control/allocation, and RTR reset/DL-up/FLR/D3hot-to-D0 timing values.
- PCIe isolation and address-translation state through ACS source validation, translation blocking, peer-to-peer redirect/egress controls, PASID enable/permission bits, and ARI function-group/next-function metadata.
- Error reporting and diagnostics through AER uncorrectable/correctable status, masks, severity fields, ECRC controls, multiple-header recording, header logs, and TLP prefix logs.

Several represented registers are status, sticky status, write-one-to-clear, self-clearing control, or capability reporting registers in PCIe hardware terms, but this generated mask header does not encode access mode or side-effect semantics. Consumers must obtain those semantics from PCIe rules, AMD hardware documentation, or the surrounding driver code.

## Dependencies

- The direct in-tree include site found for this header is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c`, which includes both `nbio/nbio_7_11_0_offset.h` and `nbio/nbio_7_11_0_sh_mask.h`.
- Matching register address and base-index macros are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`. This chunk supplies only field positions and masks.
- The macros are designed for AMDGPU register helper conventions that token-paste register and field names, especially `REG_SET_FIELD` and `REG_GET_FIELD` style APIs.
- Hardware access depends on the AMDGPU NBIO/SOC15 register access layer, such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_OFFSET`, and PCIE-port read/write helpers visible in the including NBIO 7.11 driver.
- The numeric values are an ASIC-specific NBIO 7.11.0 hardware contract. Similar PCIe field names in other NBIO generation headers are not interchangeable unless verified against the matching offset and mask headers.

## Risks And Invariants

- Numeric fidelity is the key invariant. A wrong shift or mask can silently read or program the wrong PCIe configuration bit.
- Macro spelling is part of the API. Generated helper macros and token-pasting call sites may fail to compile if a register or field token is renamed, even if the numeric value is unchanged.
- EPF prefixes must remain consistent. EPF4, EPF5, and EPF6 blocks are highly repetitive; mixing a mask from one endpoint function with another function's register offset is easy to write and not type-checked.
- The chunk starts and ends mid-register group. Local counts and completeness checks must not assume every visible register has a full shift/mask pair inside this slice.
- PCIe capability fields have standardized meanings and side effects. Incorrect programming of MSI/MSI-X, AER, ACS, PASID, ARI, DPA, power budget, BAR sizing, or link-control fields can cause enumeration failures, interrupt loss, broken isolation, bad power behavior, or link instability.
- Some registers use full-width masks such as `0xFFFFFFFFL`; consumers must not assume every macro represents a narrow field.
- Status and clear bits are not distinguished by type. Read/modify/write code must avoid accidentally clearing AER, MSI pending, link status, or other diagnostic state.
- Resizable BAR and BAR control fields must remain paired with the correct BAR number and endpoint function. Incorrect BAR size/index handling can break PCI resource assignment.
- Manual edits to this file risk divergence from the authoritative generated register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines before 46753 contain the `BIF_CFG_DEV2_EPF3_0_PCIE_PWR_BUDGET_ENH_CAP_LIST` register marker and its `CAP_ID__SHIFT` and `CAP_VER__SHIFT` definitions. This chunk starts at `NEXT_PTR__SHIFT`, so that register is only partially visible here.
- Earlier chunks contain the standard PCI, PCIe, MSI/MSI-X, SATA, vendor-specific, AER, and Resizable BAR portions of EPF3. This chunk only covers the EPF3 tail from power-budget/DPA onward.
- Lines after 49214 complete `BIF_CFG_DEV2_EPF6_0_LINK_CNTL` with additional shift fields and all masks, then continue into EPF6 link status, second-generation PCIe capability/control/status, interrupt capabilities, extended capabilities, AER, BAR, power, DPA, ACS, PASID, ARI, RTR, and later address blocks.
- The offset header is needed to map every visible `BIF_CFG_DEV2_EPF*_0_*` register name to an address and base index; this mask-only chunk cannot prove address adjacency or aliasing by itself.
- Runtime users for individual EPF3/EPF4/EPF5/EPF6 PCIe configuration fields are not visible in this chunk. The direct include site establishes availability to NBIO 7.11 code, but per-field programming paths require cross-referencing driver call sites and hardware documentation.
