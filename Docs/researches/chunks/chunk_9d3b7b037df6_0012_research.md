# Chunk Research: chunk_9d3b7b037df6_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Line range: 26937-29380

## Scope

This chunk is part of a generated AMD NBIO 7.4 register field mask header. It contains C preprocessor constants only; there are no functions, structs, inline helpers, branches, allocations, or runtime side effects in this line range.

The exported API surface is the standard generated register-field convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a hardware register field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

These macros are intended to be paired with register-address macros from `nbio_7_4_offset.h` and consumed by AMDGPU power-management, PCIe, NBIO, and virtualization code that reads or writes PCI configuration/MMIO register fields.

## Major Register Groups

### EPF0 PCIe AER and Error Reporting, lines 26937-27118

The chunk starts with the complete field set for `BIF_CFG_DEV0_EPF0_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST`; its comment appears immediately before the chunk at line 26936. This is followed by PCIe Advanced Error Reporting and logging registers for endpoint function 0:

- `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, and `PCIE_UNCORR_ERR_SEVERITY` define status, mask, and severity bits for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic egress blocked, and TLP prefix blocked errors.
- `PCIE_CORR_ERR_STATUS` and `PCIE_CORR_ERR_MASK` define correctable-error status/masking for receiver, bad TLP/DLLP, replay rollover, replay timeout, advisory nonfatal, internal, and header-log overflow conditions.
- `PCIE_ADV_ERR_CAP_CNTL` exposes first-error pointer and ECRC generation/check capabilities and enables, multi-header recording, TLP prefix logging, and completion-timeout logging capability.
- `PCIE_HDR_LOG0` through `PCIE_HDR_LOG3` and `PCIE_TLP_PREFIX_LOG0` through `PCIE_TLP_PREFIX_LOG3` provide full-width logged TLP header/prefix fields.

### EPF0 Resizable BAR, Power, DPA, and Secondary PCIe Capabilities, lines 27119-27459

This section defines extended capability-list headers and capability/control fields for several PCIe features:

- `PCIE_BAR_ENH_CAP_LIST` plus `PCIE_BAR1_CAP/CNTL` through `PCIE_BAR6_CAP/CNTL` describe resizable BAR support and selected BAR sizes for function 0.
- `PCIE_PWR_BUDGET_ENH_CAP_LIST`, `PCIE_PWR_BUDGET_DATA_SELECT`, `PCIE_PWR_BUDGET_DATA`, and `PCIE_PWR_BUDGET_CAP` expose PCIe power-budget capability fields such as power rail, type, base/scale, PM substate, and system allocation support.
- `PCIE_DPA_ENH_CAP_LIST`, `PCIE_DPA_CAP`, `PCIE_DPA_LATENCY_INDICATOR`, `PCIE_DPA_STATUS`, `PCIE_DPA_CNTL`, and `PCIE_DPA_SUBSTATE_PWR_ALLOC_0` through `_7` define dynamic power allocation capability, latency/status/control, and substate allocation bytes.
- `PCIE_SECONDARY_ENH_CAP_LIST`, `PCIE_LINK_CNTL3`, and `PCIE_LANE_ERROR_STATUS` cover link-equalization control and per-lane error state.
- `PCIE_LANE_0_EQUALIZATION_CNTL` through `PCIE_LANE_15_EQUALIZATION_CNTL` provide downstream/upstream transmitter preset and preset-hint fields for each PCIe lane.

### EPF0 ACS, ATS, PRI, PASID, Multicast, LTR, ARI, SR-IOV, and TPH, lines 27460-27754

The next block maps a broad set of PCIe extended capabilities for function 0:

- ACS capability/control registers expose source validation, translation blocking, P2P request/completion redirect, upstream forwarding, direct translation, egress control, and Enhanced Control features.
- ATS, Page Request Interface, and PASID registers define capability, enable, status, capacity, and allocation fields for address translation and process-address-space tagging.
- Multicast capability/control and address/receive/block registers cover MC function group, ECRC regeneration, number of groups, enable, base address, receive vectors, and blocking vectors.
- LTR and ARI capability/control registers describe latency tolerance reporting and alternative routing-ID interpretation support.
- SR-IOV capability/control/status and configuration registers expose VF enable/migration, VF counts, VF offset/stride/device ID, page sizes, VF BARs, and migration-state array offset fields.
- TPH requester capability/control registers expose ST mode support, interrupt-vector mode, device-specific mode, and ST table location/size fields.

### EPF0 Data Link, 16GT, Lane Margining, VF Resizable BAR, and GPUIOV Vendor-Specific Registers, lines 27755-28782

This section continues function 0 with newer PCIe and AMD vendor-specific virtualization state:

- Data Link Feature capability/status and PHY 16GT capability/control/status registers expose local/remote data-link feature support, scaled flow-control, de-emphasis, equalization, lane activity, and local/RTM parity mismatch fields.
- `LANE_0_EQUALIZATION_CNTL_16GT` through `LANE_15_EQUALIZATION_CNTL_16GT` expose 16GT per-lane downstream/upstream equalization preset fields.
- Margining capability/status plus `LANE_0_MARGINING_LANE_CNTL/STATUS` through `LANE_15_MARGINING_LANE_CNTL/STATUS` expose margining commands, payloads, ready/status bits, error counts, sample reports, and timing/voltage capability indicators per lane.
- VF resizable BAR capability/control registers mirror BAR1 through BAR6 sizing controls for virtual functions.
- `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV` and `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV` define the AMD GPU IOV vendor-specific capability header.
- GPUIOV shadow, interrupt enable/status, reset, hypervisor/VM mailbox, context, total framebuffer, offset, P2P-over-XGMI, and per-VF framebuffer registers expose virtualization control and reporting state. The per-VF framebuffer range covers `VF0_FB` through `VF30_FB`; each has start and size fields.
- GPUIOV scheduler data words expose full-width `DW*` fields for UVD, VCE, GFX, and UVD1 scheduler blocks.

### EPF1 PCI Configuration Header and Standard Capabilities, lines 28783-29280

Line 28783 starts a new generated address-block comment for `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, switching from endpoint function 0 to endpoint function 1. The chunk then maps function 1 PCI configuration space:

- Vendor/device ID, command, status, revision, class code, cache-line, latency, header, BIST, BAR1 through BAR6, adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency fields.
- Vendor capability and adapter ID write registers.
- Power-management capability, status, and control fields including PME support/status/enable, D-state, data select/scale, B2/B3 support, and soft reset.
- PCIe capability-list and core PCIe capability fields: device/port type, slot implemented, interrupt message number, device capability/control/status, link capability/control/status, and second-generation device/link capability/control/status fields.
- MSI, MSI-X, message address/data/mask/pending, table, and PBA registers.

### EPF1 Vendor-Specific and Virtual Channel Capabilities, lines 29281-29380

The chunk ends inside EPF1 PCIe Virtual Channel state:

- EPF1 vendor-specific enhanced capability header and VSEC header fields define capability ID/version/next pointer, VSEC ID/revision/length, and two scratch registers.
- `PCIE_VC_ENH_CAP_LIST`, `PCIE_PORT_VC_CAP_REG1`, `PCIE_PORT_VC_CAP_REG2`, `PCIE_PORT_VC_CNTL`, and `PCIE_PORT_VC_STATUS` define VC capability counts, reference clock, arbiter table entry size/offset/capability, load/select controls, and arbiter table status.
- `PCIE_VC0_RESOURCE_CAP/CNTL/STATUS` and `PCIE_VC1_RESOURCE_CAP/CNTL` define per-VC port arbitration capability, snoop rejection, max time slots, table offset, TC-to-VC mapping, load/select controls, VC ID, and VC enable.
- The final visible line is only `BIF_CFG_DEV0_EPF1_0_PCIE_VC1_RESOURCE_STATUS__PORT_ARB_TABLE_STATUS__SHIFT`; the matching `VC_NEGOTIATION_PENDING` shift and both masks continue after this chunk.

## Control Flow and State

There is no executable control flow in this chunk. All behavior is external: compiled driver code includes this header and uses these numeric constants with register access helpers.

The represented state is hardware register state:

- PCIe link and capability state: AER, resizable BARs, power budgeting, DPA, link equalization, data-link features, PHY 16GT state, lane margining, LTR, ARI, ATS, PRI, PASID, multicast, TPH, MSI/MSI-X, and virtual channels.
- Virtualization state: SR-IOV VF counts/BARs/page sizes, GPUIOV interrupt/reset/mailbox/context/framebuffer/scheduler registers, and per-VF framebuffer apertures.
- Status/error state: uncorrectable/correctable errors, lane errors, parity mismatch, margining results, PM/PCIe device/link status, SR-IOV status, and VC negotiation/status bits.
- Configuration/control state: command/status controls, PCIe device/link controls, BAR sizing, ACS/ATS/PASID/PRI enables, SR-IOV enables, interrupt masks, GPUIOV interrupt enables/reset, and VC arbitration/resource controls.

## Dependencies

- The header depends only on the C preprocessor and the outer include guard defined elsewhere in `nbio_7_4_sh_mask.h`.
- The constants are designed to be used with matching address macros in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`; for example, GPUIOV and EPF1 VC registers have corresponding `cfgBIF_CFG_*` address macros there.
- Visible include consumers include `amdgpu/nbio_v7_4.c`, SMU power-play tables such as `pm/swsmu/smu11/arcturus_ppt.c`, `pm/swsmu/smu13/aldebaran_ppt.c`, `pm/swsmu/smu13/smu_v13_0_6_ppt.c`, and legacy powerplay code such as `pm/powerplay/hwmgr/vega20_inc.h` and `vega20_hwmgr.c`.
- Runtime interpretation depends on AMDGPU register access macros and PCIe/NBIO hardware semantics outside this generated mask header. This file encodes bit locations only; it does not encode access type, reset value, write-one-to-clear behavior, privilege level, or sequencing rules.

## Risks

- This is generated hardware contract data. A typo in a shift or mask can compile cleanly while corrupting PCIe, SR-IOV, GPUIOV, or VC register programming at runtime.
- Several masks use high-bit values such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL`. Consumers should keep using existing unsigned 32-bit register idioms to avoid signedness or width surprises.
- Status, capability, and control registers all share the same macro style. Call sites must know whether fields are read-only, sticky, write-one-to-clear, firmware-owned, hypervisor-owned, or guest-visible from hardware documentation and surrounding driver logic.
- The GPUIOV and SR-IOV fields affect virtualization boundaries, VF memory apertures, mailbox communication, reset, interrupt delivery, and scheduling metadata. Incorrect writes can break host/guest isolation or VF provisioning.
- PCIe link training, 16GT, lane margining, AER, and VC controls can affect link stability and error reporting. These fields should not be modified outside established NBIO/PCIe sequencing.
- The chunk boundary splits register definitions at both ends, so tools analyzing only this range must not infer that the visible starting and ending registers are complete.

## Unresolved Cross-Chunk References

- The `//BIF_CFG_DEV0_EPF0_0_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` comment is immediately before the chunk at line 26936; this chunk begins with that register's shift/mask macros.
- Earlier EPF0 PCIe capability state, including device serial number capability and data words, is immediately before this range and provides context for the AER capability sequence.
- `BIF_CFG_DEV0_EPF1_0_PCIE_VC1_RESOURCE_STATUS` continues after line 29380 with the `VC_NEGOTIATION_PENDING` shift plus the masks for both visible status fields.
- After this chunk, EPF1 continues into device serial number and AER capability definitions that mirror the EPF0 sequence.
- The file-level include guard, generation metadata, prior NBIO register blocks, and later NBIO register blocks are outside this chunk.
- Register addresses are outside this file in `nbio_7_4_offset.h`; default/reset values, where present, are in separate generated default headers or hardware documentation.
