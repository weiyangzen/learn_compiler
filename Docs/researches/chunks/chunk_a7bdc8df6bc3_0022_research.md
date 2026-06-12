# Chunk Research: chunk_a7bdc8df6bc3_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`  
Line range: 51198-53640

## Scope

This chunk is a generated AMD NBIO 7.2.0 register shift/mask header section. It contains C preprocessor constants only: no functions, structs, enums, executable statements, conditionals, or owned storage. The visible API is a large set of `#define` symbols whose names encode a BIF/PCIe configuration register, a field name, and whether the constant is the field shift or mask.

The range contains 2,092 field macros: 1,046 `__SHIFT` constants and 1,046 `_MASK` constants across 349 visible register groups. It starts at the final mask of `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL`, covers the rest of a large EPF0 PCIe capability and GPU IOV section, crosses into `addressBlock: nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, then ends inside `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL`.

## APIs And Macro Surface

The exported surface is the NBIO 7.2 register-field namespace consumed by AMDGPU register access code. Each complete field normally appears as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Major macro families visible in this chunk:

- `BIF_CFG_DEV0_EPF0_0_PCIE_VC*`: virtual-channel resource status/capability/control fields for VC0 and VC1, including arbitration table status, negotiation pending state, TC-to-VC maps, VC IDs, and enable bits.
- `BIF_CFG_DEV0_EPF0_0_PCIE_*_ENH_CAP_LIST`: extended capability list headers for device serial number, AER, resizable BAR, power budget, DPA, secondary PCIe, ACS, ATS, page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data link feature, 16GT PHY, margining, VF resizable BAR, and GPU IOV vendor-specific capabilities. These expose capability ID, version, and next-pointer fields.
- `BIF_CFG_DEV0_EPF0_0_PCIE_ADV_ERR_*`, `*_UNCORR_ERR_*`, and `*_CORR_ERR_*`: AER status, mask, severity, capability/control, header log, and TLP prefix log fields. The uncorrectable sets include DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, AtomicOp egress blocked, TLP prefix blocked, and poisoned egress blocked bits.
- `BIF_CFG_DEV0_EPF0_0_PCIE_BAR*` and `PCIE_VF_RESIZE_BAR*`: resizable BAR and VF resizable BAR capability/control fields for BAR1 through BAR6.
- `BIF_CFG_DEV0_EPF0_0_PCIE_DPA_*`: dynamic power allocation capability, latency indicator, status/control, and substate power allocation registers.
- `BIF_CFG_DEV0_EPF0_0_PCIE_LANE_*_EQUALIZATION_CNTL` and 16GT lane equalization groups: per-lane downstream/upstream TX preset, hint, and status fields for lanes 0 through 15, plus 16GT link capability/control/status and parity mismatch bitmaps.
- `BIF_CFG_DEV0_EPF0_0_PCIE_ACS`, `ATS`, `PAGE_REQ`, `PASID`, `MC`, `LTR`, `ARI`, `SRIOV`, `TPH_REQR`, `DATA_LINK_FEATURE`, and `MARGINING`: PCIe extended feature fields for isolation, address translation, page request service, process address space IDs, multicast, latency tolerance reporting, alternative routing ID, virtualization, processing hints, data link feature exchange, and receiver margining.
- `BIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV*`: AMD GPU IOV vendor-specific registers. These include VSEC header fields, SR-IOV shadowing, interrupt enable/status for GFX/UVD/UVD1/VCE and HVVM mailbox events, reset control, HVVM mailbox words, context/FB partitioning, offsets/region fields, P2P-over-XGMI enable, per-VF FB descriptors for VF0-VF30, and full-width scheduler dwords for UVD, VCE, GFX, and UVD1.
- `BIF_CFG_DEV0_EPF1_0_*`: beginning of endpoint function 1 PCI configuration fields. This includes vendor/device IDs, command/status, revision/class/header/BIST, BARs, ROM/capability/interrupt fields, vendor/PMI/PCIe capability blocks, device/link capability/control/status, MSI and MSI-X capability fields, generic vendor-specific registers, and the beginning of virtual-channel port capability/control fields.

There are no callable C APIs in the chunk. Its API contract is compile-time availability and numerical correctness of these macro names and bit constants.

## Control Flow

There is no runtime control flow. Source order is still meaningful as generated documentation of the PCI configuration layout:

1. The chunk begins with the last visible mask for EPF0 VC0 resource control and then defines EPF0 VC resource status/capability/control.
2. It walks through EPF0 PCIe extended capabilities: serial number, AER, BAR resizing, power budget, DPA, secondary PCIe, per-lane equalization, ACS/ATS/PRI/PASID/MC/LTR/ARI/SR-IOV/TPH/DLF/16GT/margining/VF resize BAR.
3. It defines a large EPF0 GPU IOV vendor-specific capability region with interrupt, mailbox, framebuffer partition, and scheduler dword fields.
4. At line 53084, it enters `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` and starts EPF1 PCI configuration space from standard config header fields through MSI/MSI-X and virtual-channel capability fields.
5. The chunk ends after `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL__LOAD_VC_ARB_TABLE_MASK`; the rest of that register and subsequent EPF1 VC groups are in the next chunk.

Runtime code that includes this header performs the actual reads, writes, read/modify/write operations, polling, and ordering. This chunk only supplies bit positions and masks.

## State Model

The macros describe hardware register state; they do not define software state.

Important hardware state represented here includes:

- PCIe AER state: uncorrectable/correctable error status, masks, severity selection, first-error pointer, ECRC generation/check capability and enable bits, multiple-header recording capability, TLP prefix logging, and header log registers.
- Virtual-channel state: resource arbitration capabilities, load/select controls, table status, VC IDs, VC enable bits, and VC negotiation pending bits.
- PCIe feature state: ACS controls, ATS invalidation and STU, page request enable/reset/response failure, PASID enable/execution/privileged mode, multicast enable, LTR max snoop/no-snoop latencies, ARI forwarding, TPH requester controls, data link feature exchange, 16GT equalization and parity status, and lane margining controls/status.
- Resizable BAR state: BAR size capability bitmaps and selected BAR size fields for physical function and VF BARs.
- SR-IOV state: VF enable and migration controls/status, VF counts and offsets, VF stride/device ID, page size, VF BAR base addresses, and migration state array offset.
- GPU IOV state: command completion and hang/FLR interrupt enable/status bits for GFX/UVD/UVD1/VCE, HVVM mailbox transmit/receive valid/ack bits for VF0-VF30 plus PF, reset control, context fields, total framebuffer size, FB offset and active flags per VF, XGMI P2P enable, and scheduler dword payloads.
- EPF1 PCIe function state: command/status bits, memory/IO/bus-master enables, interrupt disable, power management capability/status, PCIe device and link capabilities, device/link control and status, PCIe capability version/type/slot/interrupt fields, MSI/MSI-X configuration, vendor-specific scratch registers, and VC port capability/control fields.

Most constants use `L`-suffixed integer literals. Masks include narrow 16-bit PCI config fields, full 32-bit fields such as `0xFFFFFFFFL`, and high-bit masks such as `0x80000000L`; consumers need unsigned-width-safe handling when composing or comparing register values.

## Dependencies And Integration

This file is included directly by `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_2.c`. The shift/mask macros are intended to be paired with the matching NBIO 7.2 offset header, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`, which provides `reg...` addresses and base indices for the same register names.

The generated names also depend on AMDGPU register helper conventions that concatenate register and field tokens to locate `__SHIFT` and `_MASK` symbols. The shift/mask header alone cannot locate an MMIO/config register; it must align with offset/default headers and the higher-level NBIO register tables or access helpers.

Nearby ASIC generations and variants contain similar NBIO generated headers, so this chunk is part of a broader generated register-description family rather than hand-written control logic.

## Risks

- A wrong shift or mask compiles cleanly but can program or decode the wrong PCIe/NBIO hardware bit.
- The range starts and ends mid-register. `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL` is incomplete at the start, and `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL` is incomplete at the end.
- Register helper code often assumes that each field has both a shift and mask macro. Boundary splits can make chunk-local checks look incomplete even when the full file is complete.
- AER status, interrupt status, mailbox valid/ack, reset, page-request, parity, and margining fields may have side effects or write-one-to-clear semantics. This header names bits but does not encode access type, reset value, volatility, or ordering rules.
- GPU IOV mailbox and per-VF fields are densely repeated for VF0-VF30. Generation drift in one VF slot or one scheduler dword would be hard to catch through normal compilation and could appear only under SR-IOV workloads.
- EPF0 and EPF1 register prefixes are similar but refer to different endpoint functions. Misusing an EPF0 mask with an EPF1 offset, or vice versa, can silently target the wrong function's PCI config state.
- High-bit masks such as interrupt/status bits at bit 31 and full-width payload masks require care if downstream code stores values in signed types.

## Unresolved Cross-Chunk References

- The shift fields and earlier masks for `BIF_CFG_DEV0_EPF0_0_PCIE_VC0_RESOURCE_CNTL` are in the previous chunk; line 51198 contains only `VC_ENABLE_MASK`.
- EPF0 standard PCIe config and earlier PCIe capability definitions precede this chunk and are needed for a full EPF0 configuration-space map.
- `BIF_CFG_DEV0_EPF1_0_PCIE_PORT_VC_CNTL__VC_ARB_SELECT_MASK`, `PCIE_PORT_VC_STATUS`, and EPF1 VC resource capability/control/status fields continue after line 53640.
- Later EPF1 GPU IOV vendor-specific fields are outside this chunk; this chunk only reaches the generic EPF1 vendor-specific and early VC capability area.
- Numeric register addresses and base indices are not defined in this `_sh_mask` range. They must be resolved through companion NBIO 7.2 offset headers.
- Access permissions, reset defaults, write-one-to-clear behavior, and hardware sequencing requirements are not visible in this generated shift/mask header and must come from the register specification or higher-level AMDGPU code.
