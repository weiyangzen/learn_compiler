# Chunk Research: chunk_353ca17346a9_0055

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 131226-133680

## Scope

This chunk is a generated-style NBIO 7.2.0 register bitfield header slice. It contains C preprocessor constants only: 2,116 `#define` entries and register/address-block comments, with no functions, structs, enums, executable statements, include directives, or include-guard boundaries visible in this range.

The exported macro convention is the standard AMD register-header contract: `REGISTER__FIELD__SHIFT` gives the low bit position and `REGISTER__FIELD_MASK` gives the field mask. Consumers combine these masks and shifts with register address macros from `nbio_7_2_0_offset.h` and with AMDGPU register access helpers.

## APIs And Data Defined

The chunk starts in the middle of the `BIF_CFG_DEV2_RC1_PCIE_ACS_CAP` definitions and completes a DEV2 RC1 PCIe capability section:

- ACS capability/control fields for source validation, translation blocking, peer-to-peer redirect/egress control, upstream forwarding, direct translated P2P, and egress vector size.
- Data Link Feature capability/status fields and DLF enhanced capability-list headers.
- PCIe 16GT PHY capability-list headers, 16GT link status bits, local/RTM parity mismatch status fields, and lane 0-15 16GT equalization preset fields.
- PCIe margining capability/status fields and per-lane margining control/status fields for lanes 0-15.

At line 131689 the chunk switches to address block `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` and defines a large `BIF_CFG_DEV0_EPF0_1_*` endpoint/function configuration-space API:

- Standard PCI configuration header fields: vendor/device IDs, command/status bits, revision/class fields, cache/latency/header/BIST, BAR1-BAR6, ROM base, capability pointer, interrupt line/pin, and timing fields.
- Power management and PCIe base capability fields: PM capability/status-control, PCIe capability header, device/link capability/control/status registers, device/link capability 2 and control/status 2.
- MSI and MSI-X fields: capability-list headers, MSI message control/address/data/mask/pending fields, 64-bit MSI variants, MSI-X table size/enable/function mask, table BIR/offset, and PBA BIR/offset.
- Vendor-specific and virtual-channel fields: VSEC headers/scratch registers, VC port capability/control/status, VC0 and VC1 resource capability/control/status, and traffic-class-to-VC mappings.
- PCIe extended capabilities: device serial number, Advanced Error Reporting uncorrectable/correctable status/mask/severity, AER capability/control, header/TLP prefix logs, resizable BAR capability/control for BAR1-BAR6, power budget, Dynamic Power Allocation, secondary PCIe capability, 8GT lane equalization, ACS, ATS, Page Request Interface, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, DLF, 16GT PHY, margining, VF resizable BAR, and GPUIOV VSEC fields.
- Virtualization/GPUIOV fields near the end: SR-IOV VF enable/count/page/BAR controls, VF resizable BAR1-BAR6 controls, GPUIOV VSEC header, SR-IOV shadow `VF_EN` and `VF_NUM`, and GPUIOV interrupt-enable bits for GFX, UVD, UVD1, VCE, and HVVM mailbox events.

Many register families are intentionally repeated by instance number. The lane equalization and lane margining blocks cover lanes 0-15; BAR and VF BAR blocks cover BAR1-BAR6; DPA substate power allocation covers substates 0-7; log and multicast address/receive/block registers appear as numbered pairs or groups. These suffixes are part of the macro API and are likely consumed through token-pasting or generated tables.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declaration order in the generated header, mirroring PCI configuration-space capability layout and address-block progression.

Typical consuming flow is indirect:

1. A NBIO implementation includes `nbio_7_2_0_offset.h` for register addresses and this `nbio_7_2_0_sh_mask.h` file for field encodings.
2. Driver code uses AMDGPU register helpers or direct mask/shift expressions to construct or decode register values.
3. The values are written to or read from NBIO/PCIe configuration registers.

Within this chunk, the semantic flow follows hardware feature negotiation and control areas rather than software branches: standard config-space identification and command/status, PM/PCIe/MSI/MSI-X capability handling, AER/error reporting, BAR sizing, power-budget/DPA controls, link equalization and margining, address translation and process-address features, SR-IOV/VF controls, and GPUIOV interrupt enables.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe hardware state that is mutable elsewhere:

- PCI command/status fields can enable I/O, memory, bus mastering, SERR, parity response, and interrupt disable behavior.
- Device/link capability and control fields govern payload/read request sizes, FLR initiation, relaxed ordering, no-snoop, link retraining/disable, ASPM/clock power management, target link speed, compliance entry, equalization status, DRS, and RTM presence.
- MSI/MSI-X fields describe interrupt message addresses/data/masks, pending bits, table sizing, and table/PBA BAR offsets.
- AER fields expose uncorrectable and correctable error status/mask/severity bits plus header and TLP-prefix logs.
- ACS/ATS/PRI/PASID/multicast/SR-IOV fields describe isolation, address translation, page request, process address space, multicast, virtual function, and migration controls.
- Resizable BAR, VF resizable BAR, power budget, and DPA fields describe negotiated memory aperture sizing and power-allocation data.
- 8GT/16GT equalization and margining fields describe per-lane PHY tuning/status and test payload controls.
- GPUIOV interrupt-enable fields gate virtualization-related GFX/UVD/UVD1/VCE completion, hang, FLR-needed, VM-busy, and hypervisor mailbox interrupts.

Because these are compile-time constants, local failures are not memory-safety bugs in this header. The practical effect of an incorrect constant is hardware misprogramming or mis-decoding in consumers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c` directly includes `nbio/nbio_7_2_0_sh_mask.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h` supplies matching register address and base-index macros. Examples for registers visible in this chunk include `regBIF_CFG_DEV2_RC1_PCIE_ACS_CNTL`, `regBIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_CONTROL`, and `regBIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE`.
- AMDGPU register helper macros outside this chunk depend on the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spelling pattern.
- Similar generated definitions exist in other NBIO generations such as `nbio_2_3_sh_mask.h`, `nbio_4_3_0_sh_mask.h`, `nbio_6_1_sh_mask.h`, and `nbio_7_7_0_sh_mask.h`; they are useful for comparison but are not substitutes for NBIO 7.2.0 values.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can silently set, clear, or interpret the wrong hardware bit in PCIe/NBIO configuration space.
- Macro names are API surface. Renaming a register, field, instance suffix, or `SHIFT`/`MASK` suffix can break token-pasting consumers even if the numeric value is unchanged.
- Repeated lane, BAR, DPA, VC, MSI, and VF blocks must remain aligned by instance number. Copy/paste drift across lane 0-15 or BAR1-BAR6 would compile but target the wrong hardware field.
- Several fields are full-width or high-bit masks such as message address/data, AER logs, BAR size-supported fields, and capability `NEXT_PTR` fields. Consumers must not assume every macro is a narrow boolean flag.
- Some registers describe high-risk controls: FLR initiation, bus mastering, SR-IOV enablement, ATS/PRI/PASID, ACS isolation, MSI/MSI-X interrupt delivery, AER severity/masks, and GPUIOV interrupt enablement. Incorrect values can affect device isolation, virtualization behavior, link stability, interrupt delivery, or error handling.
- This file is generated hardware contract data. Manual edits risk divergence from the authoritative register database and from the matching offset/default headers.

## Unresolved Cross-Chunk References

- Lines before this chunk contain the `BIF_CFG_DEV2_RC1_PCIE_ACS_CAP` comment and its first three shift definitions. This chunk begins at `P2P_COMPLETION_REDIRECT__SHIFT`, so a complete ACS capability block requires the previous chunk.
- Lines after this chunk complete `BIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_INTR_ENABLE` with `HVVM_MAILBOX_RCV_VALID_INTR_EN_MASK` at line 133681, then continue into the corresponding GPUIOV interrupt-status register. This chunk ends one mask before that enable register is complete.
- The file's include guard, earlier NBIO address blocks, later NBIO/GPUIOV fields, closing `#endif`, and generated provenance are outside this range.
- Absolute register addresses and base indices are outside this file in `nbio_7_2_0_offset.h`; this chunk only exposes field encodings.
- Default/reset values are not visible here and would need the matching NBIO default header(s) or hardware documentation.
- The exact runtime call sites that program each visible field are outside this chunk. The local search confirms the NBIO 7.2 implementation includes the header, but this chunk alone does not show which fields are actively read or written by driver code.
