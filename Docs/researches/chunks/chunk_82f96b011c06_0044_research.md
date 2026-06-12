# Chunk Research: chunk_82f96b011c06_0044

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 104198-106520

## Scope

This chunk is a generated-style C preprocessor register field header for AMD NBIO 7.7.0 PCIe/BIF blocks. It contains `#define` constants for bit shifts and masks, not executable functions. The slice starts inside `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5`, covers the remainder of the `BIFP1_1` PCIe link/transaction/flow-control mask block, covers the full visible `addressBlock: nbio_pcie1_bifp2_pciedir_p`, and starts `addressBlock: nbio_pcie1_bifp3_pciedir_p` through the first part of `BIFP3_1_PCIE_LC_CNTL`.

The chunk contains 2,184 `#define` entries: 1,094 `__SHIFT` constants and 1,090 `_MASK` constants. The count is intentionally uneven because the chunk begins and ends in the middle of register groups.

## APIs And Data Surface

The public surface is macro-only. Consumers include this header to access register field definitions by symbolic names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These definitions are intended to be paired with register address definitions from adjacent ASIC register headers and with AMDGPU register helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, `FIELD_GET`, or equivalent bitfield manipulation code. This file does not define register addresses, read/write functions, enum values, structs, inline functions, or callable APIs.

Major visible register families:

- `BIFP1_1_*`: tail of link-control, equalization, save/restore, speed control, TX, and flow-control credit masks.
- `BIFP2_1_*`: full visible port block for `nbio_pcie1_bifp2_pciedir_p`, including port control, requester ID, lane status, error handling, RX/TX credits, physical/transaction error injection, link training/control, link width, speed, L1 substates, straps, equalization, and flow-control masks.
- `BIFP3_1_*`: beginning of `nbio_pcie1_bifp3_pciedir_p`, including reserved/scratch, port control, requester ID, lane status, error/RX control, RX credits, error injection, NAK counters, and the start of link-control masks.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

- Register comment marker.
- One or more `__SHIFT` macros for fields in that register.
- Matching `_MASK` macros for the same fields.
- Next register marker.

Semantic control flow exists only in downstream code that reads or writes the hardware registers. The names expose hardware state-machine concepts such as LTSSM/link-control state, speed negotiation, electrical idle, ASPM/L1 substates, equalization, timeout handling, hot reset, replay/ACK behavior, and error-injection paths.

## State Modeled By The Chunk

The macros describe bit layout for PCIe/NBIO hardware state. Important state categories visible in this chunk:

- Link controller state and policy: `PCIE_LC_CNTL`, `PCIE_LC_CNTL2` through `PCIE_LC_CNTL12`, `PCIE_LC_TRAINING_CNTL`, and `PCIE_LC_STATE0` through `PCIE_LC_STATE5` expose link reset, L0s/L1/L23 entry and exit behavior, recovery, illegal-state handling, timeout reporting, link disable, hot reset, training, and previous/current LTSSM state snapshots.
- Link width and speed negotiation: `PCIE_LC_LINK_WIDTH_CNTL`, `PCIE_LC_SPEED_CNTL`, `PCIE_LC_SPEED_CNTL2`, `PCIE_LC_BW_CHANGE_CNTL`, and `PCIE_LC_LINK_MANAGEMENT_MASK` define fields for negotiated width, dynamic lane power, upconfigure/reconfigure, target speed override, Gen2/Gen3/Gen4/Gen5 support, speed-change attempts, bandwidth-change interrupt masking, and partner capability updates.
- Equalization and signal tuning: `PCIE_LC_FORCE_COEFF`, `PCIE_LC_FORCE_COEFF2`, `PCIE_LC_FORCE_COEFF3`, `PCIE_LC_FORCE_EQ_REQ_COEFF*`, `PCIE_LC_BEST_EQ_SETTINGS`, and `PCIE_LC_CNTL8/10/11/12` cover forced pre/cursor/post cursor coefficients, requested coefficients, FOM timing, presets, ESM timer factors, loopback equalization, 16/32 GT settings, and evaluation behavior.
- Power management: `PCIE_LC_L1_PM_SUBSTATE*`, `PCIE_LC_CNTL9`, `PCIE_LC_CNTL10`, and multiple `PCIEP_STRAP_*` fields cover ASPM L1.1/L1.2 overrides, CLKREQ/refclk handling, L1/L23 powerdown behavior, T_POWER_ON values, LTR thresholds, receiver electrical-idle handling, and strap-level defaults.
- Error behavior and injection: `PCIE_ERR_CNTL`, `PCIE_RX_CNTL`, `PCIE_RX_CNTL3`, `PCIEP_ERROR_INJECT_PHYSICAL`, and `PCIEP_ERROR_INJECT_TRANSACTION` define reporting masks, generated error bits, ignored UR/error classes, DPC/private trigger controls, poisoned TLP behavior, and injection controls for physical/link and transaction-layer faults.
- Transaction and flow control: TX/RX credit, ACK/replay, requester ID, NAK counters, FC P/NP/CPL and VC1 fields define advertised/init/status credits, outstanding request limits, replay timer/rollover behavior, ACK latency limits, expected RX sequence number, vendor-specific data/status, and per-class flow-control counters.
- Port straps and fixed attributes: `PCIEP_PORT_CNTL`, `PCIEP_STRAP_LC`, `PCIEP_STRAP_MISC`, and `PCIEP_STRAP_LC2` define port request enablement, hotplug/PME/power-fault behavior, completion payload limits, lane reversal, compliance controls, E2E prefix, OBFF, LTR, CCIX, ESM support, and lane negotiation defaults.

## Dependencies

This chunk depends on external context for meaning and safe use:

- Register address/offset headers provide the actual MMIO register identifiers. This `_sh_mask.h` file only gives field positions and masks.
- Downstream AMDGPU/NBIO/PCIe code must use the corresponding `BIFP1_1`, `BIFP2_1`, or `BIFP3_1` register address with the matching field macros. The prefixes are part of the binding; cross-port substitution would target the wrong hardware block.
- The hardware specification defines reset values, read/write permissions, write-one-to-clear behavior, side effects, and legal values. None of that policy is encoded in the masks.
- Multi-bit fields require shifting and masking together. `_MASK` values are already positioned in the final register word, while `__SHIFT` values are raw bit offsets.

## Risks

- Boundary incompleteness: line 104198 is only the final mask for `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5`; the matching shifts and previous masks are outside this chunk. Lines 106483-106520 include only part of `BIFP3_1_PCIE_LC_CNTL`; remaining masks are outside this chunk.
- Generated-header fragility: changing macro names, prefixes, masks, or shifts can silently break many downstream register accesses because preprocessor constants have no type checking.
- Port prefix confusion: many `BIFP1_1`, `BIFP2_1`, and `BIFP3_1` blocks are structurally duplicated. A copy/paste error between ports can compile while manipulating a different PCIe block.
- Field width mistakes: several fields are multi-bit values, including link width, data rate, timers, coefficients, credit counts, and requester IDs. Callers must mask and shift correctly and must not treat all fields as booleans.
- Side-effect risk: fields named reset, force, clear, inject, override, disable, mask, and trigger likely alter live PCIe link behavior or error reporting when written. The header does not distinguish status-only, control, sticky, or write-one semantics.
- Naming ambiguity: registers such as `PCIE_LC_LINK_MANAGEMENT_MASK` contain fields whose names already end in `_MASK`, producing macro names with `_MASK_MASK`. That is expected here but easy for tooling or manual parsing to mishandle.
- Signedness/width assumptions: constants use `L` suffixes and include high-bit values such as `0x80000000L`. Consumers should use unsigned 32-bit arithmetic where appropriate to avoid sign-extension issues on unusual compilation models.

## Unresolved Cross-Chunk References

- The beginning of `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5` is immediately before this chunk at lines 104190-104197. This chunk only includes `BIFP1_1_PCIE_LC_L1_PM_SUBSTATE5__LC_IGNORE_ALL_RX_ELEC_IDLE_IN_L1SS_MASK`.
- Earlier `BIFP1_1` register groups for port control, RX control, core LC control, straps, and L1 substate definitions are outside this chunk. The visible `BIFP1_1` tail should be merged with prior chunks for a complete BIFP1 view.
- The `BIFP3_1_PCIE_LC_CNTL` register continues after line 106520 with masks for `LC_DELAY_L0S_EXIT`, `LC_DELAY_L1_EXIT`, `LC_EXTEND_WAIT_FOR_EL_IDLE`, `LC_ESCAPE_L1L23_EN`, and `LC_GATE_RCVR_IDLE`; subsequent `BIFP3_1` link training and later blocks are outside this chunk.
- Any report needing actual register offsets, reset defaults, access permissions, or call sites must consult neighboring headers and source files; those are not present in this chunk.
