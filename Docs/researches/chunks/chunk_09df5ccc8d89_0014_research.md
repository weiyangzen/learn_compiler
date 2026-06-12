# Chunk Research: chunk_09df5ccc8d89_0014

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 32058-34511

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header slice. It contains C preprocessor constants for NBIF/BIF PCI configuration-space bitfields, not executable driver logic.

The range starts with the final reset-timing data registers for `BIF_CFG_DEV0_EPF3_0`, fully covers the generated `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp` address blocks, then begins `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp` and ends inside `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2`. The ending boundary splits a register group; the beginning boundary is aligned to `EPF3` RTR data but omits the preceding `EPF3` RTR enhanced capability header.

## APIs And Data Defined

- Public API surface is 2,141 `#define` macros using the generated form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The visible macros consist of 1,072 shift definitions and 1,069 mask definitions. The mismatch is caused by the chunk ending before the final `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2` masks for `ENTER_MOD_COMPLIANCE`, `COMPLIANCE_SOS`, and `COMPLIANCE_DEEMPHASIS`.
- Register comments identify 304 visible `BIF_CFG_*` register groups plus address-block comments for EPF4, EPF5, and EPF6.
- `BIF_CFG_DEV0_EPF3_0_RTR_DATA1` and `BIF_CFG_DEV0_EPF3_0_RTR_DATA2` define reset/DL-up/FLR/D3hot-to-D0 timing fields and validity bits for the tail of the EPF3 Readiness Time Reporting capability.
- `BIF_CFG_DEV0_EPF4_0_*` and `BIF_CFG_DEV0_EPF5_0_*` are complete repeated endpoint-function blocks. Each block includes conventional PCI config header fields, BARs, subsystem IDs, ROM base, interrupt line/pin, vendor capability, power-management capability/control, PCIe capability, MSI/MSI-X, SATA capability/IDP fields, vendor-specific enhanced capability, Advanced Error Reporting, resizable BAR-style capability/control fields for BAR1-BAR6, power-budgeting, DPA, ACS, PASID, ARI, and RTR timing data.
- `BIF_CFG_DEV0_EPF6_0_*` begins another repeated endpoint-function block. This chunk includes conventional header fields, power-management fields, PCIe capability fields, device/link capability and control/status fields, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, and part of `LINK_CNTL2`.

## Control Flow

There is no runtime control flow in this chunk. These definitions are compile-time register metadata.

The typical consuming flow is:

1. AMDGPU NBIO 7.11 code includes `nbio_7_11_0_offset.h` for register addresses and this header for field positions/masks.
2. Register helper macros such as `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and related PCIe-port accessors token-paste register and field names to obtain `__SHIFT` and `_MASK` constants.
3. Callers pack, mask, read, or update NBIO/BIF hardware registers through MMIO or PCIe-port register access helpers.

This chunk affects runtime behavior indirectly. Incorrect values can compile cleanly while causing a consumer to set the wrong PCI command bit, status bit, BAR control field, MSI/MSI-X field, PCIe link-control field, AER mask/severity bit, ACS/PASID/ARI control bit, or reset-timing value.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes itself.
- It defines compile-time layout for PCI configuration-space state exposed by NBIO device 0 endpoint functions 3 through 6.
- Consumer-visible state includes device/vendor identity, command/status flags, revision/class/header/BIST values, BAR and ROM apertures, subsystem identity, interrupt routing, power-management capability and control, PCIe device/link capability and control/status, MSI and MSI-X message/table/PBA state, SATA capability registers, AER error status/mask/severity/log fields, BAR sizing/control data, power-budget and DPA values, ACS/PASID/ARI controls, and RTR reset/readiness timing.
- EPF4 and EPF5 appear as full replicated endpoint-function instances with the same field families and mostly identical bit layouts. EPF6 is only partially visible in this range, so consumers of later EPF6 MSI/MSI-X/AER/ACS/PASID/ARI/RTR fields depend on later lines.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` includes this header together with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`.
- The matching offset header supplies register addresses such as `reg...` symbols. This chunk supplies only field shifts and masks.
- Runtime semantics depend on AMDGPU register helper macros and on code that chooses values and sequences hardware access. Those helpers and consumers are outside this generated header slice.
- The authoritative source for these constants is the generated ASIC register database. Neighbor ASIC headers or other NBIO versions are not interchangeable contracts even when field names look similar.

## Risks And Invariants

- Exact numeric values are the core invariant. A one-bit shift or mask error can silently change unrelated NBIO/PCIe configuration state.
- Shift/mask pairs should remain aligned at file scope. The missing EPF6 `LINK_CNTL2` masks are a chunk-boundary artifact, not a proven file-level defect.
- Token spelling is API. Renaming prefixes, register tokens, field tokens, `__SHIFT`, or `_MASK` suffixes can break token-pasted consumers even if numeric values remain unchanged.
- Repeated endpoint-function prefixes must not be mixed. Using an `EPF4` field with an `EPF5` or `EPF6` register address would target the wrong function's configuration layout.
- Many fields represent hardware status, latched errors, interrupt state, reset initiation, or capability-list pointers. Write-one-clear, read-only, side-effect, or hardware-updated semantics are not represented in this header.
- PCIe capability-list linkage fields such as `CAP_ID`, `NEXT_PTR`, `CAP_VER`, and enhanced capability `NEXT_PTR` must remain consistent with the matching offset/header layout and adjacent chunks.
- Reserved-looking names, duplicated families, and generated suffixes are intentional output from the register generator and should not be manually normalized.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the preceding `BIF_CFG_DEV0_EPF3_0_PCIE_RTR_ENH_CAP_LIST`, `PCIE_ARI_*`, and earlier EPF3 capability/header definitions that establish where the visible EPF3 RTR timing data belongs in the extended capability chain.
- Lines after this chunk complete `BIF_CFG_DEV0_EPF6_0_LINK_CNTL2` with the remaining masks, then continue into `BIF_CFG_DEV0_EPF6_0_LINK_STATUS2`, MSI/MSI-X, SATA, vendor-specific, AER, BAR, power-budgeting, DPA, ACS, PASID, ARI, and RTR definitions for EPF6.
- The offset definitions for all visible registers are in `nbio_7_11_0_offset.h`, outside this chunk.
- The code paths that actually program endpoint-function command/status, MSI/MSI-X, AER, ACS/PASID/ARI, BAR sizing, power management, link control, and readiness-time reporting are outside this generated header.
