# Chunk Research: chunk_3b98518dfebe_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 63919-66351

## Scope

This chunk is a generated AMD NBIO 2.3 shift/mask header segment. It contains only C preprocessor constants and register-group comments; there are no functions, structs, enums, includes, assignments, conditionals, or runtime statements.

The range starts inside `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_STATUS`, carrying only the remaining mask constants for that register. It then finishes the tail of the VF8 PCIe advanced-error/ATS/ARI capability definitions, defines complete PCI configuration and PCIe capability field maps for VF9, VF10, and VF11, and starts VF12 through the first two `DEVICE_CAP` shift definitions. The chunk exposes 2,136 `#define` constants: 1,063 `__SHIFT` values and 1,073 `_MASK` values across 286 register groups.

## APIs And Macro Surface

The API surface is the generated macro namespace used by AMDGPU/NBIO code to pack or extract register fields:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's low bit position.
- `<REGISTER>__<FIELD>_MASK` gives the already shifted mask for that field.

Visible endpoint-function namespaces:

- `BIF_CFG_DEV0_EPF0_VF8_0`: tail-only definitions for PCIe AER uncorrectable/correctable error status, masks, severity, AER capability/control, header logs, TLP prefix logs, ATS capability/control, and ARI capability/control.
- `BIF_CFG_DEV0_EPF0_VF9_0`, `BIF_CFG_DEV0_EPF0_VF10_0`, and `BIF_CFG_DEV0_EPF0_VF11_0`: full repeated virtual-function PCI config-space maps in this range.
- `BIF_CFG_DEV0_EPF0_VF12_0`: beginning of the next virtual-function map, from standard PCI header fields through `PCIE_CAP_LIST`, `PCIE_CAP`, and the first visible `DEVICE_CAP` shifts.

The complete VF9-VF11 maps cover:

- Standard PCI header fields: vendor/device ID, command, status, revision/class fields, cache/latency/header/BIST, BARs, CardBus CIS pointer, subsystem adapter IDs, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability list header, capability version/device type/interrupt message number, device capability/control/status, link capability/control/status, and device/link capability 2/control 2/status 2.
- MSI and MSI-X fields: MSI capability list/message control, message address/data, mask and pending fields for 32-bit and 64-bit forms, MSI-X table/PBA fields, table size, mask-all, enable, BIR, offset, and PBA offset.
- Vendor-specific and advanced PCIe capabilities: vendor-specific enhanced capability headers and scratch payloads, AER enhanced capability list, uncorrectable/correctable error status/mask/severity, AER control, header logs, and TLP prefix logs.
- ATS and ARI fields: enhanced capability headers, ATS invalidate queue depth/page alignment/global invalidate support/STU/ATC enable, ARI function group capability/control fields, and next-function number.

## Control Flow

There is no executable control flow in this chunk. The ordering is declarative and follows generated hardware register layout:

1. Complete the tail of VF8 PCIe AER, ATS, and ARI field masks.
2. Enter `nbio_nbif0_bif_cfg_dev0_epf0_vf9_bifcfgdecp` and emit the VF9 config-space field map.
3. Repeat the same map for VF10 and VF11 address blocks.
4. Enter `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp` and begin the VF12 map until the chunk boundary cuts through `DEVICE_CAP`.

Runtime behavior is supplied by consumers elsewhere: code reads or writes the matching register addresses from sibling offset headers, then applies these constants in field extraction or read/modify/write operations.

## State

This header stores no software state. It describes bit positions for hardware and PCI configuration-space state associated with SR-IOV virtual functions VF8 through VF12.

State represented in this range includes:

- PCI command/status bits such as I/O, memory, bus-mastering, parity handling, SERR, interrupt disable, capability-list presence, readiness, abort/error flags, and DEVSEL timing.
- BAR and address-like fields represented as full-width `0xFFFFFFFFL` masks for base address, ROM base, CardBus CIS, MSI address, MSI mask/pending, header log, TLP prefix, vendor scratch, table offset, and PBA offset registers.
- PCIe device/link capability and control state: payload size, read-request size, relaxed ordering, no-snoop, extended tags, FLR capability/initiation, link speed/width, ASPM controls, retrain/link-disable/common-clock, bandwidth notification, equalization/status flags, and completion timeout controls.
- Interrupt delivery state for MSI/MSI-X: multiple-message capability/enable, 64-bit and per-vector masking capability, mask bits, pending bits, MSI-X table size, table/PBA BAR indicator, function mask, and MSI-X enable.
- Error reporting state for AER: uncorrectable status/mask/severity bits for DLP, surprise down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receive overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic operation egress blocked, and TLP prefix blocked; correctable status/mask bits for receiver error, bad TLP/DLLP, replay rollover/timer timeout, advisory nonfatal, internal correctable error, and header log overflow.
- ATS/ARI capability state for address translation service controls and alternative routing interpretation function grouping.

## Dependencies

This chunk depends on the surrounding generated ASIC register set:

- Register addresses are not defined here. Consumers need the companion `nbio_2_3_offset.h` or other generated offset/address headers for the corresponding `BIF_CFG_DEV0_EPF0_VF*_0_*` registers.
- Reset/default values are not defined here. They live in companion default-value headers when available.
- Register access is external to this header, typically AMDGPU/NBIO MMIO or indexed register helpers in driver code.
- Field semantics come from AMD NBIO 2.3 hardware plus PCI/PCIe, MSI/MSI-X, AER, ATS, and ARI specifications. This chunk only encodes bit positions and masks.

## Risks

- These constants are generated hardware contract data. Manual edits to a single shift or mask can silently corrupt PCIe configuration, interrupt delivery, error reporting, link control, or virtual-function capability exposure.
- The VF9, VF10, and VF11 sections are mechanically near-identical. Search/replace or copy/paste work can easily change the wrong VF prefix while preserving a valid-looking macro name.
- Several field names legitimately contain `MASK`, producing macros such as `...__DLP_ERR_MASK_MASK`. These are generated names, not necessarily duplicate-mask typos.
- Wide `0xFFFFFFFFL` masks do not imply safe arbitrary writes. Access width, reserved bits, write-one-to-clear behavior, firmware ownership, and PCIe side effects must be determined from hardware documentation or consuming code.
- AER status/mask/severity fields and FLR/link-control bits are operationally sensitive; misuse can hide hardware errors, report incorrect severity, retrain links, or reset a virtual function.
- The chunk boundary splits complete register groups at both ends, so auditing this range alone can misclassify partial definitions as missing fields.

## Unresolved Cross-Chunk References

- Previous chunk lines before 63919 contain the beginning of `BIF_CFG_DEV0_EPF0_VF8_0_PCIE_UNCORR_ERR_STATUS`, including its shift definitions and earlier masks. This chunk starts with only the remaining masks for that register.
- The `nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp` address-block comment and the earlier VF8 standard PCI/PCIe capability fields are outside this range.
- Next chunk line 66352 and later complete `BIF_CFG_DEV0_EPF0_VF12_0_DEVICE_CAP` with remaining shifts and masks, then continue the rest of the VF12 PCIe capability map.
- Whole-file analysis should reconcile VF8 and VF12 partial groups with adjacent chunks and compare the repeated VF9-VF11 patterns against VF0-VF15 definitions elsewhere in the same generated header.
