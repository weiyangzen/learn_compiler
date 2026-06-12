# Chunk Research: chunk_9048af589d2f_0040

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`
Line range: 95026-97375

## Scope

This chunk is a generated AMD NBIO 7.2.0 register field header segment. It contains C preprocessor `#define` constants for bit shifts and bit masks, not executable code. The visible API is the macro namespace used by driver code to encode, decode, test, or modify NBIO PCIe register fields.

The chunk starts in the middle of `BIFP3_PCIE_LINK_MANAGEMENT_CNTL` mask definitions and ends in the middle of `BIFP5_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES` shift definitions. Full interpretation of those two registers requires adjacent chunks.

## APIs And Register Macro Surface

The exported surface consists of `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` macros. Values are numeric constants, generally 32-bit masks with an `L` suffix.

Major visible macro families:

- `BIFP3_*`: tail of PCIe port 3 link management plus strap, L1 substate, hot-plug, performance counter, Gen4/16GT equalization, clock-gate, save/restore, and LC control fields.
- `BIFP4_*`: a complete PCIe port 4 block beginning at `addressBlock: nbio_pcie0_bifp4_pciedir_p`. This includes TX, RX, flow-control, error, error injection, link control/training/status, power management, strap, hot-plug, performance, equalization, clock-gate, and save/restore fields.
- `BIFP5_*`: start of PCIe port 5 block at `addressBlock: nbio_pcie0_bifp5_pciedir_p`, covering reserved/scratch, port control, TX, flow-control, CCIX, lane status, error, RX, credits, error injection, NAK counter, and the start of captured LTR threshold fields.

Representative register groups in this chunk:

- Port control and scratch: `PCIEP_RESERVED`, `PCIEP_SCRATCH`, `PCIEP_PORT_CNTL`.
- TX datapath and flow control: `PCIE_TX_CNTL`, `PCIE_TX_REQUESTER_ID`, `PCIE_TX_VENDOR_SPECIFIC`, `PCIE_TX_REQUEST_NUM_CNTL`, `PCIE_TX_SEQ`, `PCIE_TX_REPLAY`, `PCIE_TX_ACK_LATENCY_LIMIT`, `PCIE_TX_NOP_DLLP`, `PCIE_TX_SKID_CTRL`, advertised/init/status/threshold credit registers.
- RX datapath and flow control: `PCIE_RX_CNTL`, `PCIE_RX_CNTL3`, `PCIE_RX_EXPECTED_SEQNUM`, `PCIE_RX_VENDOR_SPECIFIC`, allocated P/NP/CPL credits, captured LTR registers.
- Error handling: `PCIE_ERR_CNTL`, AER private mask/trigger, physical and transaction-layer error injection, NAK counters.
- Link control/training: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, width/speed controls, N-FTS, state history registers `PCIE_LC_STATE0` through `PCIE_LC_STATE5`, bandwidth-change control, CDR, lane corruption, `PCIE_LC_CNTL2` through `PCIE_LC_CNTL12`, forced coefficients, best equalization settings, link management status/mask/control, L1 PM substates, save/restore.
- Strap and capability fields: `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, `PCIEP_STRAP_LC2`, BCH ECC, HPGI, HCNT descriptor.
- CCIX-related fields: `PCIE_TX_CCIX_PORT_CNTL0/1`, `PCIE_CCIX_STACKED_BASE`, `PCIE_CCIX_STACKED_LIMIT`, `PCIE_CCIX_MISC_STATUS`, plus strap fields such as `STRAP_CCIX_EN`.

## Control Flow

There is no runtime control flow in this chunk. Control behavior is implicit in how consuming code uses these constants with register access helpers elsewhere in the driver.

The register field themes imply several hardware state machines and control paths:

- PCIe link training and recovery: `LC_TRAINING_CNTL`, `LC_CNTL*`, `LC_SPEED_CNTL`, `LC_LINK_WIDTH_CNTL`, `LC_GO_TO_RECOVERY`, `LC_AUTO_RECOVERY_DIS`, and state-history registers.
- Speed and width negotiation: Gen2/Gen3/Gen4 strap enables, target speed override, software/hardware speed-change enables, advertised/current data-rate fields, lane-width reconfiguration and upconfigure controls.
- Equalization paths: 8GT and 16GT bypass, redo, search mode, forced preset/coefficient, best setting, EQ request, FOM, scheduled RXEQ evaluation, and ESM-related PLL/init controls.
- Power management: L0s/L1/L23 behavior, ASPM and PCI PM L1.1/L1.2 overrides, CLKREQ filtering, power-down timing, deferred L1.2 exit, L1/L23 entry and wake fields.
- Interrupt/status masking: link management status bits and corresponding mask bits for speed, width, bandwidth, power-state, equalization, ESM, and low-speed request events.
- Error reporting and injection: AER, ECRC/LCRC generation/drop controls, RX ignore controls, completion timeout controls, physical-layer and transaction-layer injection selectors.

## State Represented

The macros describe hardware register state, not C variables. Visible state categories include:

- Link state and history: current and previous LC states across `LC_STATE0`-`LC_STATE5`.
- Link capabilities and negotiated values: far-end width support, link power state, link-up and port-powered-down status, current data rate, advertised data rate, partner support bits, and lane status.
- Link control policy: ASPM/L1 behavior, L23 entry/exit, receiver idle gating, RX standby, electrical-idle detection, N-FTS values, CDR settings, training timers, and recovery behavior.
- Equalization state and policy: local presets/cursors, forced 8GT/16GT coefficients, requested coefficients, best EQ settings, EQ request receive bits, and ESM configuration.
- Flow-control and credits: posted, non-posted, completion, VC1 credit fields for advertised, initialized, status, threshold, and allocated credits.
- Error and debug state: expected sequence number, replay/NAK counters, AER trigger/mask bits, ECC threshold/status, physical/transaction error injection controls.
- Hot-plug and presence state: HPGI SMI/SCI enable/status bits, private presence detect bits, slot descriptor and port-active fields.
- Capability straps: lane reversal, LTR, OBFF, extended format, CCIX, ESM, BCH ECC, compliance, lane negotiation, receiver detection, and RTM presence support.

## Dependencies

This header chunk depends on the generated register map contract for AMD NBIO 7.2.0. It provides only field offsets and masks; it does not define register addresses, register accessors, read-modify-write helpers, or semantic enums for field values.

Likely consumers are AMDGPU/NBIO PCIe code that includes this header together with related offset headers and common bitfield helpers. Correct use depends on:

- Matching each `_SHIFT` macro with the same field's `_MASK` macro.
- Using the correct BIFP instance prefix (`BIFP3`, `BIFP4`, or `BIFP5`) for the hardware port/register being accessed.
- Combining these masks with register addresses from companion `*_offset.h` or similar generated headers.
- Preserving reserved bits during register writes through read-modify-write operations.

## Risks

- Boundary incompleteness: the first visible lines are only the mask half of `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`, and the final visible lines are only the first three shift macros of `BIFP5_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`.
- Generated-name ambiguity: fields such as `*_MASK__SHIFT` and `*_MASK_MASK` in `PCIE_LINK_MANAGEMENT_MASK` are easy to misread because the hardware field itself is named with `MASK`.
- Port-copy risk: BIFP3, BIFP4, and BIFP5 blocks repeat near-identical field names. A consumer can compile successfully while using the wrong port prefix.
- Bit-width risk: many fields span multiple bits, for example thresholds, coefficients, timers, credits, state IDs, FOM, and lane masks. Callers must shift and mask values rather than ORing unshifted raw values.
- Status/control collision risk: several registers mix control, status, status-clear, override, and force bits. Blind writes could reset counters, trigger speed/link changes, force recovery, mask errors, or inject errors.
- Hardware-behavior risk: link training, equalization, speed/width negotiation, ASPM/L1 substates, and error injection fields are timing-sensitive hardware controls. Incorrect values may cause link instability, degraded PCIe bandwidth, power-management faults, or misleading diagnostics.
- Signedness/width risk: masks use `L` suffix and high-bit values such as `0x80000000L`; consumers should use unsigned-width-safe expressions when combining or comparing masks.

## Unresolved Cross-Chunk References

- `BIFP3_PCIE_LINK_MANAGEMENT_CNTL`: this chunk begins at line 95026 with masks for `CLOCK_RATE`, bandwidth hint/threshold/count, and EQ request receive bits. The corresponding comment, shift definitions, and earlier masks are in the preceding chunk.
- `BIFP3` block provenance: the visible slice includes the tail of BIFP3, but its `addressBlock` marker and earlier BIFP3 register groups are outside this chunk.
- `BIFP5_PCIEP_RX_CAPTURED_LTR_THRESHOLD_VALUES`: this chunk ends after `RX_LTR_SNOOP_THRESHOLD_VALUE`, `RX_LTR_SNOOP_THRESHOLD_SCALE`, and `RX_LTR_SNOOP_THRESHOLD_REQR` shift macros. Remaining shift macros and masks for this register continue in the next chunk.
- `BIFP5` continuation: additional BIFP5 RX captured LTR, AER, LC, strap, power-management, and save/restore definitions likely continue after line 97375, based on the complete BIFP4 pattern in this chunk.
- Semantic field values are not defined here. Meanings of encoded values such as link widths, data rates, power states, ESM rates, timers, presets, and coefficient encodings require hardware documentation or other driver enums/tables.
