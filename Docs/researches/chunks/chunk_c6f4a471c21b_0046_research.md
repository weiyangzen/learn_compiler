# Chunk Research: chunk_c6f4a471c21b_0046

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_sh_mask.h`
Line range: 108829-111162

## Scope

This chunk is a generated C preprocessor register-field map for AMD NBIO 7.7.0 PCIe/NBIO registers. It contains only `#define` constants and register-comment anchors; there are no functions, structs, enums, inline helpers, or executable statements.

The range starts inside the `BIFP4_1_PCIE_LC_CNTL9` register group and ends inside the `BIF1_PCIE_LC_STATUS1` register group. It spans 2,185 visible `__SHIFT`/`_MASK` macro definitions. The main covered areas are:

- Tail of the `BIFP4_1` PCIe link-control and TX/flow-control groups.
- A full `addressBlock: nbio_pcie1_bifp5_pciedir_p` block for `BIFP5_PCIE*` and `BIFP5_PCIEP*` port/register fields.
- Beginning of `addressBlock: nbio_pcie1_pciedir` for `BIF1_PCIE*` common PCIe fields and link-state/status history.

## APIs And Data Defined

The public API surface is the generated macro namespace:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros describe bit positions and bit masks for 32-bit NBIO/PCIe registers. Consumers combine them with matching register offsets from `nbio_7_7_0_offset.h`, usually through AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_PCIE_PORT`, `WREG32_PCIE_PORT`, and `SOC15_REG_OFFSET`.

Important visible register families include:

- `BIFP4_1_PCIE_LC_CNTL9` through `BIFP4_1_PCIE_FC_*`: link-control, 16GT/32GT equalization coefficient forcing, save/restore, speed-change control, TX replay/ACK/credit accounting, and advertised/init flow-control credits for port `BIFP4_1`.
- `BIFP5_PCIEP_*`: port scratch/control, strap fields, error-injection controls, NAK/LTR capture counters, private AER masks/triggers, BCH ECC, hot-plug GPIO/interrupt fields, and performance counter controls.
- `BIFP5_PCIE_RX_*` and `BIFP5_PCIE_TX_*`: RX error-ignore/timeout/poisoning controls, expected sequence number, RX/TX vendor-specific fields, requester IDs, skid control, TX replay, TX ACK latency, TX outstanding request limits, and RX/TX credit fields.
- `BIFP5_PCIE_LC_*`: link controller training, link-width negotiation, N-FTS, speed negotiation, previous-state history, bandwidth-change controls, CDR/lane controls, L1 PM substates, clock gating overrides, equalization coefficient forcing, link management interrupt masks, save/restore, and Gen4/Gen5 speed/equalization controls.
- `BIFP5_PCIE_FC_*`: posted, non-posted, and completion flow-control credit fields for VC0 and VC1.
- `BIF1_PCIE_*`: common `BIF1` scratch/counter/control fields, RX/CI/AER/bus controls, and link-controller previous-state/status fields.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow is indirect: driver code includes this header, selects a register offset from `nbio_7_7_0_offset.h`, composes or extracts fields with these masks/shifts, then performs MMIO/PCIE-port reads and writes.

The field names encode hardware control semantics that later code may act on:

- Enable/disable controls such as `*_EN`, `*_DIS`, `*_OVERRIDE_EN`, clock-gating disables, and software/hardware speed-change forcing.
- Link training and power-state sequencing such as `LC_TRAINING_CNTL`, `LC_LINK_WIDTH`, `LC_POWER_STATE`, `LC_L1_*`, `LC_DEASSERT_REFCLKREQ_*`, and `LC_RELEASE_CLKREQ_*`.
- Equalization and speed-change paths such as 8GT/16GT/32GT coefficient forcing, bypass/no-equalization negotiation, transmitter precoding, RXEQ evaluation retries, and failed speed-change counters.
- Error, debug, and test paths such as physical/transaction error injection, replay controls, NAK counters, debug port selection, and AER private masks/triggers.
- Status/history fields such as link-controller previous-state registers, `LC_STATUS1`, credit status/error bits, save/restore done/ack bits, and negotiated/received capability bits.

## State And Data Effects

The chunk itself has no mutable software state and performs no reads or writes. Its constants define how other code interprets and mutates hardware state.

Hardware state represented by the visible fields includes:

- PCIe link training state, link width, speed negotiation, ASPM/L1 substate behavior, refclk/clkreq behavior, and lane power management.
- PCIe equalization and coefficient state for 8GT, 16GT, and 32GT operation, including forced pre-cursor/cursor/post-cursor values, far-end `FS/LF` requests, and best equalization settings.
- Link-controller save/restore state, including enable, direction, index, data low/high words, fast restore, override, abort, and acknowledge/done status fields.
- RX/TX transaction-layer behavior, including error masking, completion timeout behavior, ordering controls, ATS/PASID-related UR handling, poisoned packet handling, replay behavior, ACK latency, and outstanding request limits.
- Flow-control credit accounting for posted, non-posted, and completion header/data credits, including advertised, initialized, allocated, current, and error status fields.
- Port-level straps, hot-plug/private GPIO interrupt fields, error-injection controls, debug output selection, and performance counter selector fields.

Because these macros target register fields, a bad shift or mask can corrupt unrelated bits in the same hardware register while still compiling cleanly.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_7.c` directly includes both `nbio/nbio_7_7_0_offset.h` and this `nbio/nbio_7_7_0_sh_mask.h` header.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h` provides the register offsets and base indices for visible registers, including `regBIFP4_1_PCIE_LC_CNTL9`, `regBIFP5_PCIE_LC_CNTL9`, `regBIFP5_PCIE_LC_SAVE_RESTORE_3`, and `regBIF1_PCIE_LC_STATUS1`.
- No matching `nbio_7_7_0_default.h` file is present beside this generated header in this tree, so reset/default values are not available from a same-version companion default header.
- The macros depend on AMDGPU's token-pasting field helpers. For example, `REG_SET_FIELD(value, BIF1_PCIE_CNTL, RX_RCB_REORDER_EN, x)` expects `BIF1_PCIE_CNTL__RX_RCB_REORDER_EN_MASK` and `BIF1_PCIE_CNTL__RX_RCB_REORDER_EN__SHIFT` to exist with exact names.
- Actual access policy, sequencing, locking, and read-modify-write behavior are outside this chunk in AMDGPU NBIO/PCIe code and lower-level MMIO helpers.

## Risks And Invariants

- The primary invariant is exact fidelity to the hardware register database. One-bit drift in a mask or shift silently changes which hardware field is read or written.
- Complete fields normally appear as a `__SHIFT` and `_MASK` pair under the same register prefix. This chunk intentionally violates local completeness at the start and end because the requested range cuts through register groups.
- Register prefixes are semantically significant. `BIFP4_1`, `BIFP5`, and `BIF1` fields may have similar names but belong to different register blocks and offsets.
- Link-control fields are high risk: clock request/refclk behavior, L1 substates, speed-change forcing, equalization bypass, transmitter precoding, and save/restore controls can affect PCIe link stability or recovery.
- Error-injection fields under `BIFP5_PCIEP_ERROR_INJECT_*` should not be programmed accidentally; they are designed to synthesize physical- or transaction-layer failures.
- RX error-ignore and timeout fields can suppress reporting or change handling of malformed, unsupported, poisoned, PASID/ATS, completion-timeout, or ordering cases.
- Reserved or strap-like fields should be treated conservatively by consumers. Without defaults in this directory, preserving read-modify-write state is safer than writing broad constants.
- The generated `0x...L` suffix style is part of the existing header convention and should be preserved for compatibility with C macro users.

## Unresolved Cross-Chunk References

- Lines before 108829 contain the `//BIFP4_1_PCIE_LC_CNTL9` anchor plus the lower `__SHIFT` definitions for bits 0x0 through 0x14. This chunk starts at `LC_CLKGATE_WAIT_FOR_REFCLKACK__SHIFT`.
- Lines after 111162 contain the remaining `BIF1_PCIE_LC_STATUS1` masks for `LC_OPERATING_LINK_WIDTH` and `LC_DETECTED_LINK_WIDTH`, then subsequent `BIF1_PCIE` register groups.
- Absolute register addresses for all visible field macros are outside this chunk in `nbio_7_7_0_offset.h`.
- The hardware register generator/source database is not present here, so field meanings are inferred from generated names and grouping rather than validated against vendor register documentation.
- The runtime code that decides when to program these fields is outside this generated header; this chunk alone cannot determine safe sequencing for PCIe link training, L1 power management, speed changes, error injection, or save/restore operations.
