# Chunk Research: chunk_fd230343ca4d_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`  
Line range: 29381-31815

## Scope

This chunk is a generated AMD NBIO 7.4 register shift/mask header slice. It exports C preprocessor constants only: `__SHIFT` bit offsets and `_MASK` bit masks for PCI/PCIe configuration-space fields. There are no functions, structs, calls, branches, loops, allocations, locks, or direct register reads/writes in this range.

The range starts in the middle of `BIF_CFG_DEV0_EPF1_0_PCIE_VC1_RESOURCE_STATUS`, covers the remaining `BIF_CFG_DEV0_EPF1_0` physical-function PCIe capability and GPUIOV vendor-specific register fields, then crosses an address-block marker at line 31244 into `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`. The final section begins the `BIF_CFG_DEV0_EPF0_VF0_0` virtual-function configuration space and ends inside `BIF_CFG_DEV0_EPF0_VF0_0_PCIE_CORR_ERR_STATUS`.

## Exported APIs and Macro Families

- The public API is the macro namespace. Each field is represented as a pair such as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; fields whose hardware names already include `MASK` generate names such as `*_MASK_MASK`.
- `BIF_CFG_DEV0_EPF1_0` tail macros include VC1 resource status, device serial number capability/data, PCIe Advanced Error Reporting capability/status/mask/severity/header logs/TLP prefix logs, resizable BAR capability/control for BAR1-BAR6, power-budgeting, Dynamic Power Allocation, secondary PCIe/link-control, lane error/equalization, ACS, ATS, Page Request Interface, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, data-link feature, 16GT PHY/link/equalization, lane margining, VF resizable BAR, and GPUIOV vendor-specific registers.
- The GPUIOV vendor-specific region exposes VSEC header fields, SR-IOV shadow mode, interrupt enable/status bits for GFX/UVD/UVD1/VCE command completion, self recovery, FLR-needed, VM-busy transitions, and HVVM mailbox events. It also exposes reset control, mailbox payload/control fields, context/FB totals and offsets, P2P-over-XGMI enable, VF0-VF30 frame-buffer size/offset allocation fields, and scheduler data words for UVD, VCE, GFX, and UVD1 engines.
- The `BIF_CFG_DEV0_EPF0_VF0_0` virtual-function block starts with standard PCI configuration fields: vendor/device ID, command/status, revision/class/interface, cache-line/latency/header/BIST, BAR1-BAR6, adapter/ROM/capability pointer, interrupt line/pin, PCIe capability list/header, device/link capability/control/status, PCIe capability 2 registers, MSI/MSI-X structures, vendor-specific capability/header/scratch registers, and early AER uncorrectable/correctable error fields.

## Control Flow and Programming Model

This chunk has no executable control flow. The hardware programming model is implied by the field names and by the pairing of these masks with companion offset headers:

- Driver code can compose or extract config-space values by shifting field values by `__SHIFT` and masking with `_MASK`.
- Error-reporting fields imply read/modify/write and status-handling flows around AER: uncorrectable status, masks, severity selection, correctable status/masks, header logs, and TLP prefix logs.
- PCIe capability fields imply setup and discovery flows for BAR sizing/enabling, link control, lane equalization/margining, SR-IOV VF counts/strides/BARs, ATS/PRI/PASID, ACS isolation, multicast routing, LTR, TPH, DPA, and 16GT link features.
- GPUIOV fields imply PF-side virtualization management flows: enable or observe per-engine virtualization interrupts, exchange HVVM mailbox state with VFs, reset GPUIOV state, allocate per-VF framebuffer regions, and expose engine scheduling descriptors.
- VF0 config fields imply guest/VF-facing PCI configuration behavior: enabling memory/bus-master/interrupt behavior, programming BARs, observing link/device status, configuring MSI/MSI-X, and reporting AER conditions.

## State Represented

The macros describe hardware bit layout, not software-owned state. Visible state categories include:

- PCIe AER state for EPF1 and VF0: data-link, poisoned/surprise-down, flow-control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast-blocked TLP, atomic-op egress blocking, TLP-prefix blocking, correctable replay/DLLP/TLP/advisory statuses, masks, severities, and logs.
- PCIe capability/configuration state: serial numbers, enhanced capability list IDs/versions/next pointers, BAR capability/control, power budgeting, dynamic power allocation, link control/status, lane equalization, lane margining, ACS/ATS/PRI/PASID/multicast/LTR/ARI/SR-IOV/TPH/DLF/16GT capabilities.
- GPUIOV virtualization state: SR-IOV shadow control, interrupt enable/status, reset control, HVVM mailbox transaction/receive-valid bits for VF0-VF30, mailbox payload fields, function context and framebuffer allocation size/offset fields, P2P-over-XGMI enable, and engine scheduler dwords.
- VF0 PCI configuration state: command/status bits, class/revision identity, BARs, interrupt routing, PCIe device/link caps and controls, completion-timeout/ARI/atomic/IDO/LTR/OBFF controls, MSI/MSI-X address/data/mask/pending/table/PBA fields, vendor scratch fields, and AER fields.

## Dependencies and Consumers

This header slice depends only on C preprocessor inclusion and AMD's generated ASIC register naming convention. It must be paired with companion NBIO 7.4 offset/base-index headers that define the actual configuration-space register addresses for the `BIF_CFG_DEV0_EPF1_0` and `BIF_CFG_DEV0_EPF0_VF0_0` registers.

Expected consumers are AMDGPU NBIO, PCIe, SR-IOV, virtualization, and register-access helpers that combine register offsets with these masks and shifts. This chunk does not define reset defaults, allowed enumerated values, access permissions, write-one-to-clear behavior, lock/power sequencing, polling timeouts, or whether a field is PF-only, VF-visible, read-only, write-only, sticky, or side-effecting.

## Risks

- The chunk starts mid-register. `BIF_CFG_DEV0_EPF1_0_PCIE_VC1_RESOURCE_STATUS` has only one shift and the two masks visible here; its comment and first shift are in the previous chunk.
- The chunk ends mid-register. `BIF_CFG_DEV0_EPF0_VF0_0_PCIE_CORR_ERR_STATUS` includes only the first six `__SHIFT` definitions through `ADVISORY_NONFATAL_ERR_STATUS`; remaining shifts and masks continue in the next chunk.
- The address-block transition at line 31244 is semantically important. Treating all macros as one PF register window would mix EPF1 physical-function and EPF0 VF0 configuration-space layouts.
- These constants directly control MMIO/config-space bit placement. Incorrect masks or shifts can corrupt adjacent fields, including link control, SR-IOV VF counts, BAR sizing, AER masks/severities, GPUIOV mailbox state, and VF-visible command/status bits.
- Many fields are status, interrupt, reset, mask, severity, pending, or mailbox handshake bits adjacent to configuration fields. Callers must preserve unrelated bits and follow hardware-specific clear/ack/reset semantics that are not expressed in this header.
- Repeated per-lane and per-VF families invite indexing mistakes: lane 0-15 equalization/margining blocks, VF0-VF30 framebuffer/mailbox bits, BAR1-BAR6 capability/control blocks, and multiple engine scheduler dword ranges are structurally similar but not all have identical field widths.
- High-bit masks such as `0x80000000L` and full-width masks such as `0xFFFFFFFFL` are `L`-suffixed constants. Downstream code should treat them as unsigned register bitfields to avoid signedness surprises.

## Unresolved Cross-Chunk References

- Lines before 29381 are required to reconstruct the full `BIF_CFG_DEV0_EPF1_0_PCIE_VC1_RESOURCE_STATUS` block and earlier EPF1 PCIe capability context.
- Lines after 31815 are required to complete `BIF_CFG_DEV0_EPF0_VF0_0_PCIE_CORR_ERR_STATUS` and continue the VF0 AER/configuration-space macros.
- Companion NBIO 7.4 offset/base-index headers are required to bind these masks and shifts to actual config-space offsets and addressing domains.
- Driver source outside this generated header is required to determine valid values, reset defaults, PF/VF access rules, mailbox protocols, SR-IOV sequencing, AER clear semantics, interrupt handling, link training/equalization policy, and whether fields are consumed directly or through generated register tables.
