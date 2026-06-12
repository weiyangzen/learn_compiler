# Chunk Research: chunk_03c1d78e1119_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 43999-46479

## Scope

This chunk is a slice of the generated NBIO 7.0 shader/register mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, runtime statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,125 `#define` entries for PCI configuration-space bit positions and masks. The visible naming convention is the AMD generated register-header pattern: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the packed field mask. Consumers combine these constants with matching register address/offset symbols from the NBIO 7.0 offset header and with AMDGPU register field helper macros.

## APIs And Data Defined

The chunk exports compile-time field metadata for NBIO/NBIF PCIe configuration blocks under `BIF_CFG_DEV0_*`. The visible register families are centered on endpoint functions EPF4, EPF5, EPF6, and the beginning of EPF7:

- EPF4 continuation: the chunk starts inside `BIF_CFG_DEV0_EPF4_1_MSI_CAP_LIST`, then completes EPF4 MSI, MSI-X, SATA, vendor-specific extended capability, Advanced Error Reporting, BAR extended capability, power budget, Dynamic Power Allocation, ACS, and ARI field macros.
- EPF5 full address block: line 44496 introduces `addressBlock: nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`. The block includes standard PCI config header fields, vendor/device identity, command/status, revision/class fields, cache/latency/header/BIST fields, BAR1-BAR6, subsystem adapter IDs, ROM base, capability pointer, interrupt line/pin, min/max latency, vendor capability, power-management capability/status, PCIe capability, device/link capability and control/status registers, MSI/MSI-X, SATA, vendor-specific extended capability, AER, BAR extension, power budget, DPA, ACS, and ARI.
- EPF6 full address block: line 45412 introduces `addressBlock: nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`. It mirrors the EPF5 layout with the same standard PCI, PCIe, MSI/MSI-X, SATA, AER, BAR, power, DPA, ACS, and ARI macro families, but all symbols are prefixed `BIF_CFG_DEV0_EPF6_1_`.
- EPF7 beginning: line 46328 introduces `addressBlock: nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`. This chunk covers the standard PCI header through the first mask of `BIF_CFG_DEV0_EPF7_1_PMI_CAP`.

Important field groups visible in this chunk include:

- PCI command/status controls: I/O access, memory access, bus mastering, special cycles, memory-write-invalidate, parity response, SERR, interrupt disable, interrupt status, capability-list support, DEVSEL timing, target/master aborts, system error, and parity-detected fields.
- Standard identity and header fields: vendor ID, device ID, revision, programming interface, subclass, base class, cache line, latency timer, header type, device type, BIST, BAR payloads, subsystem vendor/device IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Power management fields: PM capability list, PM version, PME clock, device-specific init, auxiliary current, D1/D2 support, PME support, power state, no-soft-reset, PME enable/status, data select/scale, and bridge extension fields where visible.
- PCIe capability fields: PCIe capability list, port type, slot implementation, interrupt message number, function-level reset, device capabilities, device control/status, link capabilities/control/status, second-generation capability/control/status fields, and slot capability/control/status placeholders.
- Interrupt capability fields: MSI capability list/control, 64-bit message address/data, per-vector mask and pending bits, MSI-X capability list/control, MSI-X table BIR/offset, and MSI-X PBA BIR/offset.
- Extended capability fields: vendor-specific extended capability header and scratch registers, AER capability/status/mask/severity/control/header logs/TLP prefix logs, resizable BAR capability/control for BAR1-BAR6, power budget, DPA, ACS, and ARI.

The EPF5 and EPF6 regions are highly repetitive by design. They expose parallel macro APIs for separate endpoint functions, and consumers may depend on the exact EPF instance suffix embedded in each macro name.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor definitions influence control flow only indirectly when included by C files that assemble or decode register values.

Typical consuming flow:

1. An AMDGPU or power-management source includes `nbio_7_0_sh_mask.h` with a matching NBIO offset header.
2. Code uses field helpers such as token-pasted `REG_SET_FIELD`/`REG_GET_FIELD` style macros, or direct mask/shift expressions, to build values for NBIO/PCIe configuration registers.
3. The resulting values are written to, or read from, hardware configuration registers through AMDGPU MMIO/config access paths.

Within this range, the visible constants describe PCIe endpoint configuration state rather than executable policy. Any behavioral sequencing, error handling, or hardware programming order is outside the chunk.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layouts for mutable hardware state in NBIO/NBIF PCIe configuration space:

- PCI command and status fields can enable or report memory, I/O, bus-mastering, error, and interrupt behavior.
- BAR and ROM fields describe address window payloads used by PCI resource enumeration and mapping.
- PM, DPA, and power budget fields describe power-management capabilities, status, and allocation data.
- MSI/MSI-X fields describe interrupt capability, enablement, target addresses/data, masks, pending bits, table location, and PBA location.
- AER fields describe correctable/uncorrectable error status, masks, severities, header logs, ECRC controls, and TLP prefix logging.
- ACS and ARI fields describe peer-to-peer redirection, translation blocking, upstream forwarding, function grouping, and next-function metadata.

Because this file is pure macro data, local memory safety is not an issue. The relevant failure mode is hardware misconfiguration in consumers if a field shift or mask is wrong, missing, duplicated under the wrong EPF prefix, or paired with a register offset for a different function.

## Dependencies

- Direct include sites found in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- The matching register-address definitions are expected from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h`; this chunk supplies only field shifts and masks.
- Consumers depend on AMDGPU register access and bitfield helper macros that expect exact generated names of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- The macro values encode an ASIC contract for NBIO 7.0. Similar symbols may exist in other NBIO generation headers, but the numeric layouts here should be treated as hardware-specific data.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit error in a shift or mask can silently set, clear, or read a different hardware field.
- Macro spelling is part of the API. Token-pasting helpers and generated tables can fail to compile if a register or field macro is renamed even when the numeric value is unchanged.
- EPF instance prefixes must not be mixed. EPF5, EPF6, and EPF7 symbols have similar field layouts, so copy/paste or generation errors can compile while targeting the wrong endpoint function.
- Repeated extended-capability structures must stay aligned with PCIe capability formats. MSI/MSI-X, AER, ACS, ARI, BAR extension, DPA, and power-budget fields are interpreted by standard PCIe logic and by hardware-specific code.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must not assume every macro represents a narrow bitfield.
- Reserved fields appear in standard PCIe capability placeholders. Consumers should preserve reserved bits according to the hardware programming model rather than inventing values from this header alone.
- The range starts and ends mid-register-group. Chunk-local completeness checks must account for definitions immediately outside the requested range.
- This is generated-style data. Manual edits risk divergence from the authoritative register database and the matching offset header.

## Unresolved Cross-Chunk References

- Lines immediately before this chunk contain the `BIF_CFG_DEV0_EPF4_1_MSI_CAP_LIST` heading and its `CAP_ID__SHIFT` entry. This chunk starts at `NEXT_PTR__SHIFT` and then the two masks, so EPF4 MSI capability-list coverage is incomplete locally.
- Lines before 43999 also contain the earlier EPF4 standard PCI, PCIe capability, device/link, and slot capability macros. This chunk only sees EPF4 from the end of MSI capability-list onward.
- Lines after 46479 complete `BIF_CFG_DEV0_EPF7_1_PMI_CAP` with the remaining masks, then continue into EPF7 PM status/control and later PCIe capability blocks. EPF7 coverage in this chunk is only the standard header plus a partial PM capability.
- Absolute MMIO/config offsets, register address macros, and any base-index metadata are outside this chunk in the matching NBIO offset header and surrounding source files.
- The actual programming paths that read or write EPF4/EPF5/EPF6/EPF7 configuration fields are outside this chunk. This report identifies include-level consumers, but the chunk itself does not reveal which individual macros are exercised at runtime.
