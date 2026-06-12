# Chunk Research: chunk_1d8a6d7efbec_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 70902-73235

## Scope

This chunk is a generated AMD NBIO 7.0 register field shift/mask header slice. It contains C preprocessor constants only: 2,182 visible `#define` directives and 148 generated comment anchors. There are no functions, structs, enums, inline helpers, executable statements, or direct runtime side effects.

The exposed API is the generated register-field naming convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a hardware register field.
- `REGISTER__FIELD_MASK`: bit mask for the same hardware register field.

These constants are consumed with the matching NBIO register offset header and AMDGPU register access helpers to pack, extract, test, or update PCIe/NBIO MMIO fields.

## Register Blocks And APIs

### BIFP4 continuation, lines 70902-71728

The range starts in the middle of the BIFP4 PCIe port block. Lines 70902-70903 are the last visible masks for `BIFP4_PCIEP_NAK_COUNTER`, whose comment and shift definitions start before this chunk.

Visible BIFP4 groups then cover:

- Captured LTR interrupt/status and threshold fields: `BIFP4_PCIEP_RX_CAPTURED_LTR_CTRL_STATUS` and `BIFP4_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`.
- Link controller policy and training fields: `BIFP4_PCIE_LC_CNTL`, `BIFP4_PCIE_LC_TRAINING_CNTL`, `BIFP4_PCIE_LC_LINK_WIDTH_CNTL`, `BIFP4_PCIE_LC_N_FTS_CNTL`, and `BIFP4_PCIE_LC_SPEED_CNTL`.
- Link state observation fields: `BIFP4_PCIE_LC_STATE0` through `BIFP4_PCIE_LC_STATE5`.
- Link management interrupt/status/control fields: `BIFP4_PCIE_LINK_MANAGEMENT_CNTL2`, `BIFP4_PCIE_LINK_MANAGEMENT_STATUS`, `BIFP4_PCIE_LINK_MANAGEMENT_MASK`, and `BIFP4_PCIE_LINK_MANAGEMENT_CNTL`.
- Additional link-controller tuning and equalization controls: `BIFP4_PCIE_LC_CNTL2` through `BIFP4_PCIE_LC_CNTL7`, `BIFP4_PCIE_LC_BW_CHANGE_CNTL`, `BIFP4_PCIE_LC_CDR_CNTL`, `BIFP4_PCIE_LC_LANE_CNTL`, `BIFP4_PCIE_LC_FORCE_COEFF`, `BIFP4_PCIE_LC_BEST_EQ_SETTINGS`, and `BIFP4_PCIE_LC_FORCE_EQ_REQ_COEFF`.
- Strap, low-power, and ordering fields: `BIFP4_PCIEP_STRAP_LC`, `BIFP4_PCIEP_STRAP_MISC`, `BIFP4_PCIE_LC_L1_PM_SUBSTATE`, `BIFP4_PCIE_LC_L1_PM_SUBSTATE2`, and `BIFP4_PCIE_LC_PORT_ORDER`.
- ECC, HPGI, descriptor, and performance counter fields: `BIFP4_PCIEP_BCH_ECC_CNTL`, `BIFP4_PCIEP_HPGI_PRIVATE`, `BIFP4_PCIEP_HPGI`, `BIFP4_PCIEP_HCNT_DESCRIPTOR`, and `BIFP4_PCIEP_PERF_CNTL_COUNT_TXCLK`.

### BIFP5 complete port block, lines 71729-72887

The comment `addressBlock: nbio_pcie0_bifp5_pciedir_p` opens a complete visible BIFP5 PCIe direction-port block. It repeats the same field model as adjacent BIFP instances but with the `BIFP5_` prefix.

Major field families include:

- Basic port storage/control: `BIFP5_PCIEP_RESERVED`, `BIFP5_PCIEP_SCRATCH`, and `BIFP5_PCIEP_PORT_CNTL`.
- Transmit path configuration: `BIFP5_PCIE_TX_CNTL`, requester ID, vendor-specific field, request-number control, sequence/replay controls, ACK latency limit, advertised/initial posted, non-posted, and completion credits, credit status, and FCU thresholds.
- Receive and flow-control state: `BIFP5_PCIE_P_PORT_LANE_STATUS`, `BIFP5_PCIE_FC_P`, `BIFP5_PCIE_FC_NP`, `BIFP5_PCIE_FC_CPL`, `BIFP5_PCIE_ERR_CNTL`, `BIFP5_PCIE_RX_CNTL`, expected sequence number, RX vendor-specific field, `BIFP5_PCIE_RX_CNTL3`, and allocated RX posted, non-posted, and completion credits.
- Error-injection and counters: `BIFP5_PCIEP_ERROR_INJECT_PHYSICAL`, `BIFP5_PCIEP_ERROR_INJECT_TRANSACTION`, `BIFP5_PCIEP_NAK_COUNTER`, captured LTR status, and captured LTR threshold values.
- Link controller, training, width, speed, low-power, equalization, link-management, strap, HPGI, BCH ECC, descriptor, and TXCLK performance-counter groups matching the BIFP4 visible families.

The BIFP5 section is the most self-contained part of this chunk: its address-block marker, early TX/RX fields, link-controller fields, and final HPGI/perf-counter fields are all visible inside the requested range.

### BIFP6 beginning, lines 72888-73235

The comment `addressBlock: nbio_pcie0_bifp6_pciedir_p` starts the BIFP6 port block. This chunk contains the front part of BIFP6 through the shift definitions for `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`.

Visible groups include:

- Basic port storage/control: `BIFP6_PCIEP_RESERVED`, `BIFP6_PCIEP_SCRATCH`, and `BIFP6_PCIEP_PORT_CNTL`.
- TX setup and flow control: `BIFP6_PCIE_TX_CNTL`, requester ID, vendor-specific field, request-number control, sequence/replay fields, ACK latency, advertised/initial posted, non-posted, and completion credits, credit status, and FCU thresholds.
- RX and error-control fields: `BIFP6_PCIE_P_PORT_LANE_STATUS`, flow-control posted/non-posted/completion registers, `BIFP6_PCIE_ERR_CNTL`, `BIFP6_PCIE_RX_CNTL`, expected sequence number, vendor-specific RX fields, `BIFP6_PCIE_RX_CNTL3`, and allocated RX credit registers.
- Physical and transaction error-injection fields, NAK counters, captured LTR control/status, and the first six captured LTR threshold shift definitions.

The BIFP6 block is incomplete in this chunk. The masks for `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` and later BIFP6 link-controller registers continue after line 73235.

## Control Flow

There is no local C control flow. This chunk influences runtime behavior indirectly through macro expansion:

1. NBIO/AMDGPU code includes `nbio_7_0_sh_mask.h` with the matching offset header.
2. Driver code or generated register-list macros select a register and field by name.
3. Existing MMIO helpers use the `__SHIFT` and `_MASK` constants to form register values or decode register reads.
4. Hardware behavior changes only when external code performs the actual MMIO read, write, or read-modify-write.

Incorrect constants here can still compile cleanly while changing the bits that external code reads or writes.

## State Represented

The state represented is PCIe/NBIO hardware state, not software-owned memory state. Important state categories are:

- Link training and policy state: L0/L1/L23 behavior, reset, wake, FTS, speed change, lane width, compliance, hot reset, de-emphasis, equalization, and link disable/idle controls.
- Link observation state: LC state registers, link-management status/mask/control fields, bandwidth-change signaling, and lane/port status fields.
- Flow-control and transaction state: TX advertised/init credits, TX credit status, RX allocated credits, posted/non-posted/completion flow-control fields, sequence/replay counters, ACK latency, and request-number control.
- Error handling and diagnostics: PCIe error control, RX ignore/error bits, physical-layer and transaction-layer error injection, NAK counters, BCH ECC fields, and HPGI/private HPGI fields.
- Power-management and latency tolerance: LTR captured status/thresholds, L1 PM substate fields, ASPM/PMI related fields, strap-derived link controls, and low-power entry/exit delay fields.
- Performance and metadata: TXCLK performance counter fields, HCNT descriptor fields, port order, scratch, reserved, and vendor-specific fields.

The macros do not encode access type. A field may be read-only, write-one-to-clear, sticky, strap-derived, debug-only, or sequencing-sensitive according to hardware documentation outside this header.

## Dependencies

- The surrounding include guard, license, and earlier register groups are outside this chunk in the same generated header.
- Register addresses are supplied by the matching NBIO 7.0 offset header; this file only supplies field shifts and masks.
- Visible repository include sites for `nbio_7_0_sh_mask.h` include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu10_inc.h`.
- Runtime use depends on AMDGPU/NBIO register access helpers and on token-pasting/register-list conventions that expect exact generated names.
- The BIFP4, BIFP5, and BIFP6 blocks are generated instance variants of the same PCIe direction-port register schema. Cross-instance comparison is useful for validation, but each prefix maps to a distinct hardware port instance.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong shift or mask can target the wrong bitfield while leaving all C syntax and macro references valid.
- Several masks use high bits, including `0x80000000L` and wide multi-bit masks. Consumers should preserve existing unsigned register-width idioms and avoid signedness-sensitive transformations.
- Error-injection fields are intentionally dangerous if written by mistake; they can force physical-layer or transaction-layer PCIe errors.
- Link reset, training, speed, width, ASPM/PMI, L1 substate, and strap-control fields are sequencing-sensitive. Writing them outside the expected NBIO/PCIe flow can break link training or power management.
- Status, mask, and control names are similar across link-management registers. Automated tooling must not infer access semantics solely from suffixes such as `STATUS`, `MASK`, or `CNTL`.
- BIFP instances are repetitive but not interchangeable. A token-paste or copy/paste bug changing `BIFP5_` to `BIFP6_` can route a valid field update to a different port.
- The requested line range splits register definitions at both ends, so chunk-local validators must tolerate partial register groups.

## Unresolved Cross-Chunk References

- The `BIFP4_PCIEP_NAK_COUNTER` comment and its shift definitions are immediately before line 70902; this chunk starts with only its two mask definitions.
- Earlier BIFP4 TX/RX/error-injection groups and the `addressBlock` marker for the BIFP4 instance are outside this chunk.
- `BIFP6_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` is incomplete: line 73235 ends after the six shift definitions, while its six mask definitions continue after this chunk.
- The BIFP6 link-controller, strap, L1 substate, HPGI, descriptor, and performance-counter groups are expected to continue after line 73235 by analogy with BIFP4 and BIFP5 but are not visible here.
- Register offsets, base address mapping, register access helpers, access-type rules, reset defaults, and hardware sequencing requirements are all external to this generated shift/mask slice.
