# Chunk Research: chunk_d8f059aa95db_0029

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 68771-71199

## Scope

This chunk is a generated-style C preprocessor register field map for AMD NBIO 2.3 BIF configuration space, specifically SR-IOV virtual-function configuration blocks under `BIF_CFG_DEV0_EPF0`. It contains only `#define` constants and register-name comments; there are no functions, structs, enums, includes, branches, loops, or executable statements in this range.

The visible API surface is a set of field-level macros named:

- `BIF_CFG_DEV0_EPF0_VF15_0_...__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF15_0_...__<FIELD>_MASK`
- `BIF_CFG_DEV0_EPF0_VF16_0_...__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF16_0_...__<FIELD>_MASK`
- `BIF_CFG_DEV0_EPF0_VF17_0_...__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF17_0_...__<FIELD>_MASK`
- `BIF_CFG_DEV0_EPF0_VF18_0_...__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF18_0_...__<FIELD>_MASK`
- `BIF_CFG_DEV0_EPF0_VF19_0_...__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF19_0_...__<FIELD>_MASK`

The range contains 2,137 `#define` lines: 1,069 `__SHIFT` definitions and 1,068 `_MASK` definitions across 281 visible register namespaces. The one-definition imbalance is caused by the chunk ending after the `VF19_0_INTERRUPT_PIN__INTERRUPT_PIN__SHIFT` macro, before its matching mask.

## Register Groups Covered

The chunk starts in the middle of `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS` and then finishes the tail of the VF15 PCIe Advanced Error Reporting and enhanced capability groups:

- AER uncorrectable error status/mask/severity fields for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, AtomicOp egress blocked, and TLP prefix blocked errors.
- AER correctable error status/mask fields for receiver error, bad TLP/DLLP, replay rollover/timer timeout, advisory non-fatal error, internal correctable error, and header-log overflow.
- AER capability/control fields such as first error pointer, ECRC generation/check capability and enable bits, multi-header recording, TLP prefix log presence, and completion-timeout log capability.
- Header-log and TLP-prefix-log dword fields.
- ATS enhanced capability list, ATS capability/control, ARI enhanced capability list, ARI capability, and ARI control.

The chunk then covers complete field-mask/shifter sets for three full virtual-function address blocks:

- `nbio_nbif0_bif_cfg_dev0_epf0_vf16_bifcfgdecp`, introduced at line 68988.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf17_bifcfgdecp`, introduced at line 69684.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf18_bifcfgdecp`, introduced at line 70380.

For each full VF16/VF17/VF18 block, the field groups follow the same PCI/PCIe configuration-space layout:

- Basic PCI configuration header fields: vendor ID, device ID, command, status, revision ID, programming interface, subclass, base class, cache line size, latency, header type, BIST, six BARs, CardBus CIS pointer, subsystem/vendor adapter ID, ROM base address, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability fields: capability-list header, PCIe capability flags, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2.
- MSI and MSI-X fields: MSI capability list, MSI message control, message address low/high, message data, masks, pending bits, 64-bit data/mask/pending variants, MSI-X capability list, MSI-X message control, table descriptor, and pending-bit-array descriptor.
- Vendor-specific PCIe enhanced capability fields: enhanced capability list, vendor-specific header, and two vendor-specific payload registers.
- PCIe AER fields: AER enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, TLP header logs, and TLP prefix logs.
- ATS and ARI extended capability fields: ATS enhanced capability list/cap/control and ARI enhanced capability list/cap/control.

The final visible address block is `nbio_nbif0_bif_cfg_dev0_epf0_vf19_bifcfgdecp`, beginning at line 71076. This chunk includes only the beginning of VF19: vendor/device ID through interrupt line and the shift half of interrupt pin.

## APIs And Data Model

Each `//BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>` comment introduces a register field namespace. The macros beneath it define how callers pack or extract fields from that register:

- `__SHIFT` macros encode the least-significant bit position of a field.
- `_MASK` macros encode the already-shifted field mask.
- Full-width 32-bit fields, such as BARs, message addresses, masks, pending bits, TLP header logs, and prefix logs, use `0xFFFFFFFFL`.
- Byte-sized PCI configuration fields use masks such as `0xFFL`; word-sized IDs and controls use masks such as `0xFFFFL`, `0x0000FFFFL`, or `0xFFFF0000L`.
- PCI/PCIe bitfields use one-bit or contiguous multi-bit masks, for example command enable bits, status bits, Max Payload/Read Request size fields, link speed/width fields, MSI table offsets/BIRs, and AER capability flags.

The data model is entirely declarative. These constants expose hardware register layouts but not register addresses, reset values, access permissions, write-one-to-clear behavior, or value enumerations. Callers must combine these masks and shifts with register address macros from the matching NBIO offset header or generated register tables.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated declaration pattern:

1. Optional address-block comment for a VF configuration block.
2. Register namespace comment.
3. All visible `__SHIFT` macros for that register.
4. All visible `_MASK` macros for that register.
5. The next register namespace comment.

This ordering helps humans and generators pair fields with registers, but it has no execution semantics after preprocessing.

## State Represented

The visible state is PCI and PCIe configuration-space state for virtual functions VF15 through VF19:

- PCI command and status state: I/O, memory, bus-master, SERR, interrupt-disable, parity/error, target/master abort, DEVSEL timing, capability-list presence, and related legacy PCI fields.
- Device identity and class-code state: vendor/device ID, revision, programming interface, subclass, base class, subsystem vendor ID, and subsystem ID.
- Resource state: six BARs, ROM BAR, CardBus CIS pointer, capability pointer, and interrupt line/pin values.
- PCIe device/link capability state: payload limits, phantom functions, extended tags, endpoint L0s/L1 latency, attention/power indicators, role-based error reporting, slot power values, link speed/width/aspm/clock/port-number data, and link training/status bits.
- PCIe device/link control state: error reporting enables, relaxed ordering, max payload/read request sizes, no-snoop, aux power, BCR FLR, ASPM and read-completion boundary, common clock, retrain/link disable, hardware autonomous speed disable, target link speed, compliance, equalization, and de-emphasis controls.
- MSI/MSI-X state: capability metadata, enable/multiple-message fields, 64-bit and per-vector masking capability, table and PBA offsets/BIRs, message address/data, masks, and pending bits.
- PCIe AER state: uncorrectable/correctable error status, masks, severity classification, error capability/control, header logs, and TLP prefix logs.
- ATS and ARI state: enhanced capability list IDs/versions/next pointers, ATS invalidate queue depth/page-aligned/global invalidate capability, ATC enable and STU fields, ARI function-group capabilities/enables, and next-function/function-group fields.

The repeated VF16/VF17/VF18 pattern indicates per-VF configuration-space replicas. The values are not independent software variables; they describe bit positions in hardware-backed configuration registers.

## Dependencies

This chunk depends on surrounding generated AMD register-header conventions:

- Register address or index macros are not defined here. These field masks must be paired with another header, likely the corresponding `*_d.h` or generated offset file for `nbio_2_3`.
- Consumers are expected to use AMDGPU register helpers or equivalent read/modify/write logic that applies `_MASK` and `__SHIFT` consistently.
- Access semantics are not represented. Names such as `STATUS`, `MASK`, `SEVERITY`, `HDR_LOG`, `PENDING`, `CAP`, `CNTL`, and `EN` hint at use, but do not prove read-only, write-one-to-clear, self-clearing, or writeability rules.
- The field meanings follow PCI/PCIe, AER, ATS, ARI, MSI, and MSI-X specifications. This file supplies bit layouts but not protocol-level sequencing requirements.

There are no local type, function, or include dependencies visible in the chunk itself.

## Risks

- The chunk starts at line 68771 inside `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS`; the register comment and any earlier fields for that register are outside this chunk. A merged report must not treat the VF15 uncorrectable error status register as complete based only on this chunk.
- The chunk ends at line 71199 after `BIF_CFG_DEV0_EPF0_VF19_0_INTERRUPT_PIN__INTERRUPT_PIN__SHIFT`; the matching `_MASK` macro and the remainder of VF19 are outside this chunk.
- Full-width masks such as `0xFFFFFFFFL` expose entire register dwords. Callers still need access semantics before writing them, especially for BARs, MSI message addresses/data, pending bits, AER logs, and status registers.
- AER status, mask, and severity fields share similar names but have different semantics. Code that confuses `*_STATUS`, `*_MASK`, and `*_SEVERITY` can accidentally clear/report, mask, or reclassify PCIe errors.
- PCIe capability/control fields contain multi-bit encoded values, not arbitrary integers. For example payload size, read request size, link speed, link width, ASPM, table BIR, and offsets must be masked and shifted with valid encoded values.
- Several field names are repeated verbatim across VF16, VF17, and VF18, differing only by VF number. Copy/paste or code-generation mistakes can target the wrong VF namespace while still compiling cleanly.
- Reserved or capability-dependent behavior is not visible. Fields indicating capability presence do not imply that enabling the corresponding control bit is legal in every device state.

## Unresolved Cross-Chunk References

- `BIF_CFG_DEV0_EPF0_VF15_0_PCIE_UNCORR_ERR_STATUS`: this chunk contains lines 68771-68802, the visible tail of the register's shift/mask definitions. The comment and any earlier fields are in the previous chunk.
- `BIF_CFG_DEV0_EPF0_VF15_0` before the AER tail: the earlier VF15 PCI configuration and PCIe capability fields are outside this chunk.
- `BIF_CFG_DEV0_EPF0_VF19_0_INTERRUPT_PIN`: this chunk contains only the shift definition at line 71199. Its mask and all subsequent VF19 capability, MSI/MSI-X, AER, ATS, and ARI fields are in the next chunk.
- Register address definitions for all visible `BIF_CFG_DEV0_EPF0_VF*_0_*` registers are not present in this `*_sh_mask.h` range.
- Reset values, legal enumerations, access types, write-clear behavior, and hardware sequencing constraints are not visible here and must come from other generated headers, AMD hardware documentation, or consuming driver code.
