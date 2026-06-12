# Chunk Research: chunk_65a64c813987_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 104964-107428

## Scope

This chunk is a middle slice of the generated NBIO 7.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, executable statements, include directives, or include-guard boundaries are visible in this range.

The range defines 2,079 `#define` entries plus generated register comments. The macro API follows the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the low bit index, and `REGISTER__FIELD_MASK` gives the packed mask. These constants are intended to be paired with matching register address definitions from `nbio_7_0_offset.h` and, where relevant, reset values from `nbio_7_0_default.h`.

## APIs And Data Defined

The visible API is compile-time bitfield metadata for NBIF/BIF PCI configuration-space registers under device 0 endpoint-function blocks:

- The chunk starts inside the tail of `BIF_CFG_DEV0_EPF0_3_PCIE_PAGE_REQ_STATUS`, then covers the remainder of the EPF0_3 PCIe advanced-capability tail. This includes outstanding Page Request Interface capacity/allocation, PASID capability/control, TPH requester capability/control, multicasting capability/control/address/block fields, LTR, ARI, SR-IOV capability/control/status/VF layout fields, and AMD GPU IOV vendor-specific capability fields.
- `BIF_CFG_DEV0_EPF0_3_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` defines the GPU IOV vendor-specific layout for SR-IOV shadow state, interrupt enable/status bits for GFX/UVD/VCE command completion and hang/FLR/VM-busy events, a soft PF FLR bit, HVVM mailbox DW0-DW2 fields, context metadata, total frame-buffer accounting, per-VF frame-buffer size/offset entries for VF0 through VF15, and UVD/VCE/GFX scheduler payload words DW0 through DW8.
- At line 105520 the chunk opens address block `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` and defines a broad EPF1_2 PCI config header and extended-capability map. This includes standard PCI header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/cache/latency/header/BIST, BAR1-BAR6, subsystem IDs, ROM base, capability pointer, interrupt line/pin, min/max latency), vendor capability, power-management capability/status-control, PCIe capability blocks, MSI/MSI-X, VSEC scratch fields, VC resources, device serial number, AER, BAR enhanced capability, power budgeting, DPA, secondary PCIe capability/lane equalization, ACS, ATS, PRI, PASID, TPH, MC, LTR, ARI, SR-IOV, and GPU IOV vendor-specific fields.
- The EPF1_2 PCIe capability block exposes device and link fields such as payload size, phantom functions, extended tags, L0s/L1/link bandwidth, slot clock, link training, target speed, equalization phase status, lane error status, and per-lane equalization control for lanes 0-15.
- The EPF1_2 AER block defines uncorrectable status/mask/severity bits for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic-op egress blocked, and TLP prefix blocked. It also defines correctable status/mask bits, advanced error capability/control, header log DW0-DW3, and TLP prefix log DW0-DW3.
- At line 107260 the chunk starts address block `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` and defines the EPF2_2 standard PCI header prefix through the first mask of `PMI_STATUS_CNTL`. This visible EPF2 section covers vendor/device IDs, command/status, revision/class fields, BAR1-BAR6, subsystem/ROM/capability/interrupt/min-max latency fields, vendor capability, adapter ID write alias, PMI capability list, PMI capability, and the beginning of PMI status/control.

Several families are deliberately repeated by endpoint function or instance number. The EPF0_3 and EPF1_2 GPU IOV sections have matching VF0-VF15 frame-buffer fields and UVDSCH/VCESCH/GFXSCH DW0-DW8 payload words. EPF1_2 lane equalization is repeated for lanes 0-15. EPF1_2 and EPF2_2 standard PCI header fields share the same bit layouts under different register prefixes.

## Control Flow

There is no runtime control flow in this chunk. The visible constants affect control flow indirectly when driver code uses field helpers or manual mask/shift expressions to construct values for PCI config, extended-capability, SR-IOV, IOMMU/ATS/PRI/PASID, error-reporting, and GPU virtualization registers.

Typical consuming flow:

1. NBIO 7.0 consumers include `nbio_7_0_offset.h` for register addresses and `nbio_7_0_sh_mask.h` for field metadata.
2. Code uses token-pasting helpers such as `REG_SET_FIELD` or `REG_GET_FIELD`, or equivalent mask/shift expressions, with the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
3. The resulting bit patterns are written through MMIO/SMN/config-space access paths or decoded from hardware state.

The chunk itself cannot branch, allocate, or call anything. Its control significance is that it describes which bits control PCIe capabilities, VF enablement, mailbox status, AER reporting, and endpoint link/resource features.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. It describes externally mutable hardware/configuration state:

- PCI command/status fields can enable I/O, memory, bus mastering, SERR, interrupts, and expose parity/abort/error status.
- Power-management fields describe D-state, PME, bus-power, data-select/scale, and reset behavior.
- PCIe device/link fields describe payload and request sizes, relaxed ordering, no-snoop, error reporting enables, link speed/width/training state, target link speed, ASPM/L1 behavior, and equalization state.
- MSI/MSI-X fields describe interrupt message control, mask/pending state, table/PBA BAR indicator and offsets.
- VC, ACS, ATS, PRI, PASID, TPH, LTR, ARI, MC, SR-IOV, and BAR enhanced-capability fields describe traffic classes, peer-to-peer isolation, address translation, page requests, PASID enablement, TPH steering, latency tolerance, alternative routing, multicast, VF layout, VF BARs, and migration state.
- GPU IOV vendor-specific fields describe VF shadow state, PF/VF mailbox handshake bits, interrupt causes/enables for engine events, soft PF FLR, per-VF frame-buffer accounting, and scheduler data words.

Because this is compile-time data, local memory corruption is not a failure mode. Incorrect values or names would instead misprogram hardware fields or make token-pasting consumers fail to compile.

## Dependencies

- Direct include users in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`, each including both NBIO 7.0 offset and shift/mask headers. `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c` includes the matching offset header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_offset.h` supplies the corresponding `mm...`, `ix...`, or `smn...` address constants. This chunk only supplies field positions and masks.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_default.h` supplies default values for many registers in this range, including the EPF0_3/EPF1_2 GPU IOV and EPF1_2 PCIe capability registers.
- Common AMDGPU register helpers depend on exact macro spelling. Token-pasting calls require `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names to match the register and field tokens used by consumers.
- The PCIe concepts represented here also depend on kernel PCI/SR-IOV/IOMMU-level semantics, but this header does not include or call those APIs.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can enable the wrong PCIe capability, hide or expose the wrong error status, corrupt VF resource accounting, or break mailbox handshakes.
- Macro names are part of the API. Renaming a register prefix, field token, endpoint suffix, or instance number can break token-pasting consumers even if the numeric value remains unchanged.
- Repeated layouts must remain aligned. VF0-VF15 frame-buffer fields, HVVM mailbox per-VF ack/valid bits, scheduler DW0-DW8 fields, BAR1-BAR6 fields, VC0/VC1 resources, and lane 0-15 equalization fields are copy-patterned and easy to misalign.
- Full-width masks such as `0xFFFFFFFFL` represent payload registers, base addresses, logs, scratch fields, and allocation/capacity values. Consumers must not assume every macro describes a narrow field.
- Several generated field names embed spelling from the hardware source, for example `TPH_REQR_EXTND_TPH_REQR_SUPPORED`; consumers may rely on that exact spelling.
- The slice starts and ends in the middle of register definitions. Completeness checks must account for boundary lines outside this requested chunk.
- This file is generated-style hardware contract data. Manual edits risk diverging from the authoritative register database and from matching offset/default headers.

## Unresolved Cross-Chunk References

- Lines before 104964 contain the beginning of `BIF_CFG_DEV0_EPF0_3_PCIE_PAGE_REQ_STATUS`, including its comment and earlier shift/mask definitions. This chunk starts only at `PRG_RESPONSE_PASID_REQUIRED_MASK`.
- The full `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` address block and earlier EPF0_3 PCIe capability definitions are outside this chunk.
- Lines after 107428 complete `BIF_CFG_DEV0_EPF2_2_PMI_STATUS_CNTL`, adding the remaining masks for `NO_SOFT_RESET`, `PME_EN`, `DATA_SELECT`, `DATA_SCALE`, `PME_STATUS`, `B2_B3_SUPPORT`, `BUS_PWR_EN`, and `PMI_DATA`, then continue through the rest of the EPF2_2 PCIe capability map.
- The actual register addresses, base-index values, and default/reset values are outside this chunk in `nbio_7_0_offset.h` and `nbio_7_0_default.h`; they are needed to map these bitfields to concrete MMIO/config-space locations and reset behavior.
- Runtime programming paths for SR-IOV, ATS/PRI/PASID, AER, MSI/MSI-X, GPU IOV mailbox, and VF frame-buffer allocation are not visible in this header slice. The specific macros in this chunk appear primarily as generated contract data rather than directly referenced by name in the limited C-code search performed for this chunk.
