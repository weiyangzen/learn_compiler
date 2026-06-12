# Chunk Research: chunk_c298f3432bfa_0045

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 106521-108828

## Scope

This chunk is a generated-style C preprocessor segment from the AMD NBIO 7.7.0 register shift/mask header. It contains only register field macros and register-name comments; there are no functions, structs, enums, variables, or executable C statements.

The range starts in the middle of `BIFP3_1_PCIE_LC_CNTL`, with only the final mask definitions for delay, electrical-idle wait, L1/L23 escape, and receiver-idle gating visible. It then completes many `BIFP3_1` PCIe link-control, strap, TX, and flow-control groups, enters the `nbio_pcie1_bifp4_pciedir_p` address block, and continues through the beginning of `BIFP4_1_PCIE_LC_CNTL9`. The range ends before the remaining `BIFP4_1_PCIE_LC_CNTL9` shifts and all of its masks.

## APIs And Macro Surface

The exported interface is a large set of C preprocessor constants:

`<register>__<field>__SHIFT`
`<register>__<field>_MASK`

Within this slice there are 2,189 `#define` entries. The macros provide bit positions and bit masks for 32-bit PCIe/NBIO registers. Consumers normally combine these definitions with register address macros from companion ASIC register headers and AMDGPU register read/modify/write helpers.

Major `BIFP3_1` groups in this chunk include:

- Link control and training: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_SPEED_CNTL2`, and `PCIE_LC_STATE0` through `PCIE_LC_STATE5`.
- Link policy and power management: `PCIE_LC_CNTL2` through `PCIE_LC_CNTL12`, `PCIE_LC_BW_CHANGE_CNTL`, `PCIE_LC_LINK_MANAGEMENT_MASK`, `PCIE_LC_L1_PM_SUBSTATE` through `PCIE_LC_L1_PM_SUBSTATE5`, and `PCIE_LC_SAVE_RESTORE_1/2`.
- Equalization and coefficients: `PCIE_LC_FORCE_COEFF`, `PCIE_LC_FORCE_EQ_REQ_COEFF`, `PCIE_LC_FORCE_COEFF2/3`, `PCIE_LC_FORCE_EQ_REQ_COEFF2/3`, `PCIE_LC_BEST_EQ_SETTINGS`, `PCIE_LC_CNTL8`, and `PCIE_LC_CNTL9`.
- Strap and ECC controls: `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, `PCIEP_STRAP_LC2`, and `PCIEP_BCH_ECC_CNTL`.
- TX and flow-control accounting: `PCIE_TX_SEQ`, `PCIE_TX_REPLAY`, `PCIE_TX_ACK_LATENCY_LIMIT`, `PCIE_TX_CREDITS_*`, `PCIE_TX_VENDOR_SPECIFIC`, `PCIE_TX_NOP_DLLP`, `PCIE_TX_REQUEST_NUM_CNTL`, `PCIE_TX_CREDITS_STATUS`, and `PCIE_FC_*` including VC1 variants.

Major `BIFP4_1` groups visible in this chunk include:

- Address-block entry and basic port registers: `PCIEP_RESERVED`, `PCIEP_SCRATCH`, `PCIEP_PORT_CNTL`, `PCIE_TX_REQUESTER_ID`, and `PCIE_P_PORT_LANE_STATUS`.
- Error, RX, and credit controls: `PCIE_ERR_CNTL`, `PCIE_RX_CNTL`, `PCIE_RX_EXPECTED_SEQNUM`, `PCIE_RX_VENDOR_SPECIFIC`, `PCIE_RX_CNTL3`, `PCIE_RX_CREDITS_ALLOCATED_*`, `PCIEP_ERROR_INJECT_PHYSICAL`, `PCIEP_ERROR_INJECT_TRANSACTION`, and `PCIEP_NAK_COUNTER`.
- Link-control groups matching the `BIFP3_1` layout: `PCIE_LC_CNTL`, `PCIE_LC_TRAINING_CNTL`, `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_N_FTS_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_STATE0` through `PCIE_LC_STATE5`, `PCIE_LC_CNTL2` through `PCIE_LC_CNTL8`, `PCIE_LC_LINK_MANAGEMENT_MASK`, strap/L1SS/ECC groups, and the partial `PCIE_LC_CNTL9` group at the chunk boundary.

## Control Flow Encoded By Fields

There is no software control flow in this header range. The field names do, however, encode hardware state-machine and driver sequencing concepts:

- PCIe link training and LTSSM behavior is represented by training control fields, current/previous LC state history, compliance receive flags, hot-reset exit, recovery timeouts, speed-change controls, and data-rate advertisement/override fields.
- Link width and speed renegotiation are controlled through reconfiguration, upconfiguration, dynamic-lane power state, target link speed override, advertised data rate, link partner capability, and bandwidth-change fields.
- L0s, L1, L1.1, L1.2, L23, CLKREQ, refclk, and power-gating transitions are represented by many inactivity timers, abort timers, block/defer flags, refclk request rules, L1 substate overrides, and power-on timing fields.
- Equalization flow is exposed through forced coefficient fields, requested coefficient fields, best-EQ settings, figure-of-merit timing, loopback equalization controls, ESM controls, and retrain/evaluation event masks.
- Event/interrupt style handling appears in `PCIE_LC_LINK_MANAGEMENT_MASK`, where each bit masks an event such as speed updates, width updates, equalization requests, ESM requests, save/restore changes, and link-partner capability requirements.
- TX/RX flow-control state is captured through advertised/init/allocated credits, replay counters, NAK counters, expected sequence numbers, ACK latency limits, and completion timeout controls.
- Error-injection groups provide explicit physical-layer and transaction-layer fault injection fields for validation or hardware diagnostics, not ordinary runtime link management.

## State Represented

The chunk models per-port PCIe/NBIO register state for the `BIFP3_1` and `BIFP4_1` instances:

- Link state: current and previous LTSSM states, training mode, data rate, advertised/partner-supported generations through Gen5, link width, lane power state, and upconfigure capability.
- Power-management state: ASPM, PCI-PM, L1 substate overrides, CLKREQ behavior, refclk gating, common-mode restore timing, LTR thresholds, FCH target addresses, and L1.2 power-on delay controls.
- Equalization state: forced cursor/pre-cursor/post-cursor coefficients for multiple rates, other-end FS/LF values, acceptable presets, loopback equalization status, and related ESM timing.
- Error and recovery state: error-reporting masks, malformed/unsupported/completion error ignores, ECRC and prefix error ignores, receiver error controls, physical/transaction error injection, BCH ECC threshold/status, and NAK/replay counters.
- Credit and packet accounting: posted, non-posted, and completion credit fields for TX advertisement/initialization and RX allocation, plus VC1 flow-control mirrors in the `BIFP3_1` tail.
- Strap state: hardware strap-derived lane reversal, compliance behavior, receiver-detect bypass, E2E prefix, OBFF, LTR, CCIX-related support, ESM capabilities, and auto speed-negotiation disables.

## Dependencies

Visible direct dependencies are limited to the C preprocessor. These macros depend on broader generated register-header conventions:

- Matching register address/offset definitions for the same `BIFP3_1_*` and `BIFP4_1_*` register names, likely in a companion NBIO offset/header file.
- AMDGPU/NBIO register access helpers that use `__SHIFT` and `_MASK` macros to extract fields or compose read/modify/write values.
- Hardware documentation or generated register databases that define legal values for multi-bit fields such as link widths, power states, data rates, timers, coefficient encodings, and error-injection modes.
- Neighboring chunks of this same oversized header for incomplete register groups at the beginning and end of this range.

## Risks And Sharp Edges

- The chunk boundaries split register groups. `BIFP3_1_PCIE_LC_CNTL` is already in progress at line 106521, and `BIFP4_1_PCIE_LC_CNTL9` is incomplete at line 108828. A merge step must not treat either boundary group as fully researched from this chunk alone.
- The header mechanically exposes low-level control bits, including reset, forced coefficient, error injection, clock-gating override, power-gating, and link retrain controls. Incorrect read/modify/write usage can disturb the PCIe link or mask hardware faults.
- Several multi-bit fields occupy high bits, including masks such as `0xE0000000L`, `0xF0000000L`, `0xC0000000L`, and `0xFFFFFFFFL`. Consumers should use unsigned-width-safe register types when shifting or composing values.
- Repeated `BIFP3_1` and `BIFP4_1` register layouts are very similar but not interchangeable. Copying a macro between instances or address blocks can silently target the wrong port.
- Event mask names sometimes end with `_MASK_MASK` because the field itself is named `..._MASK` inside the `PCIE_LC_LINK_MANAGEMENT_MASK` register. This is expected generated naming but easy to confuse with the normal suffix convention.
- Strap fields and status fields are read-mostly or hardware-derived by naming. Driver code should avoid treating every exposed mask as a safe writable policy knob.
- Error-injection fields are present in the `BIFP4_1` portion. Any diagnostic code using them needs strict gating so these macros are not used in ordinary initialization or recovery paths.

## Unresolved Cross-Chunk References

- Lines before 106521 are required for the beginning of `BIFP3_1_PCIE_LC_CNTL`, including the register comment, all `__SHIFT` definitions, and the first mask definitions through `LC_DELAY_COUNT_MASK`.
- Lines after 108828 are required to complete `BIFP4_1_PCIE_LC_CNTL9`; this chunk includes only the first 20 shift macros for that register and none of its mask definitions.
- The final per-file report must reconcile this chunk with adjacent chunks to describe the whole `BIFP3_1` block, the whole `BIFP4_1` block, and the larger repeated BIFP instance pattern across the generated header.
- This chunk alone cannot identify active call sites or runtime semantics. Usage must be checked in AMDGPU/NBIO driver sources and in paired register-offset headers outside this line range.
