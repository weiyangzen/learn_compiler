# Chunk Research: chunk_4577f770cf89_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_6_0_sh_mask.h`
Line range: 4471-9120

## Scope

This chunk is a middle slice of the generated GMC 6.0 register shift/mask header. It contains only C preprocessor constants and no structs, enums, functions, inline helpers, executable statements, or include-guard boundaries.

The slice defines 4,650 `#define` lines arranged as 2,325 `*_MASK` / `*__SHIFT` pairs. Each pair names one bitfield inside a memory-controller register and gives the field mask and least-significant-bit shift. The range starts inside the `MC_IO_DEBUG_DQB2L_OFSCAL_D0` register definition and ends inside the `MC_SEQ_TRAIN_WAKEUP_MASK` register definition, so both boundaries are partial.

## APIs And Data Defined

The public API exposed by this chunk is a generated macro namespace for GMC 6.0 bitfields. Macro names follow the shape `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. Consumers combine these with matching register-offset macros from adjacent generated headers and with register access helpers that extract, compose, or update fields.

Major visible macro families:

- `MC_IO_DEBUG_*`: large debug field blocks for DQB2L, DQB3 high/low lanes, EDC, WCDR, WCK, and `MC_IO_DEBUG_UP_0` through `MC_IO_DEBUG_UP_159`. Most of these registers expose four byte-wide fields named `VALUE0` through `VALUE3` at shifts 0, 8, 16, and 24.
- `MC_IO_*CNTL*` and `MC_IO_PAD_CNTL*`: memory IO pad, DPHY/APHY receive/transmit control, drive strength, VREF, loopback, power, bypass, delay, and pad clock/data gating fields.
- `MCLK_PWRMGT_CNTL`, `MC_MEM_POWER_LS`, `MC_NPL_STATUS`, `MC_PHY_TIMING*`, and `MC_PMG_*`: memory-clock power management, low-power setup/hold, delay status, PHY timing, automatic power-management commands, and MRS/EMRS command field layouts.
- `MC_RD_*`: read-client throttle and grouping fields for CB, DB, HUB, TC0/TC1, local/system/graphics/other client groups, burst settings, stall behavior, prescalers, and lazy timers.
- `MC_RPB_*`: return path/bus arbitration, BIF/XPB switching, CID queue read/write/extract controls, outstanding request debug, efficiency timers, write combining, switch counters, and RPB performance counter controls.
- `MC_SEQ_*`: memory sequencer fields for bit/byte remapping, CAS/RAS/misc timing, command generation, DRAM mode, FIFOs, IO debug, reserved words, MPLL overrides, performance counters, power-gating controls, read control, RX framing, status, supervisor control/status, timers, training, EDC thresholds, and wakeup capture/clear/control/edge/mask state.

Several families are duplicated across memory channels or instances, commonly with `_D0` and `_D1` suffixes. Other repeated blocks distinguish byte lanes (`BYTE0` through `BYTE3`), bit remap banks (`B0` through `B3`), DPHY instances (`DPHY0`, `DPHY1`), APHY/DPHY transmit paths, low-power variants (`_LP`), and training wakeup register roles (`CAPTURE`, `CLEAR`, `CNTL`, `EDGE`, `MASK`).

## Control Flow

There is no runtime control flow in this chunk. The macros participate in control flow only indirectly through code that programs GMC registers:

1. A driver source includes this generated mask header and the companion GMC 6.0 offset/header files.
2. Register tables or token-pasting helper macros refer to `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` constants.
3. Read/modify/write helpers use the mask and shift to clear, insert, or decode specific bitfields in a 32-bit MMIO register value.
4. Hardware behavior changes after the computed values are written to memory-controller registers.

Errors in this data can therefore redirect later control decisions: an incorrect shift or mask may configure the wrong PHY lane, power state, timing field, arbitration slot, training event, or sequencer control bit while still compiling cleanly.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its constants describe hardware state layout.

Visible state domains include:

- PHY and IO debug state: byte-lane debug values, clock select, miscellaneous control, offset calibration, RX EQ, RX phase, RX VREF calibration, TX boost pull-up/pull-down, TX phase, TX slew, CDR phase size, dynamic power, and EQ power modes.
- Pad and PHY electrical state: drive strength, VREF selection, power-on/power-off bits, delay synchronization, output fall behavior, APHY/DPHY RX/TX biasing, loopback, DLL control, bypass, termination, reset, and clock-gating fields.
- Memory and power-management state: MCLK/DLL readiness, low-power setup/hold, power-management command addresses, self-refresh and stutter controls, MRS/EMRS command encodings, power-gate hardware/software controls, and idle/timing delays.
- Arbitration and client throttling state: read grouping for graphics/local/system/other clients, burst/stall behavior, RPB queue selection, PCIe ordering, outstanding request counters, write combining, and performance counter selection/status.
- Sequencer state: address mapping, channel disable, FIFO synchronization, DRAM mode flags, CAS/RAS/misc timings, low-power timing variants, bit/byte remap fields, read-control delays, RX framing maps, status bits, supervisor micro-control, test-command generation, timers, training thresholds, and wakeup capture/clear/control/mask fields.

The data is mostly 32-bit field layout. Many masks use `L`-suffixed constants such as `0xff000000L` and `0xffffffffL`; consumers should continue treating these as hardware-width constants rather than C signed arithmetic values.

## Dependencies

- The companion register-offset header for this ASIC family provides the register addresses that pair with these masks and shifts. This chunk only describes fields, not MMIO offsets.
- AMDGPU GMC register access code depends on generated naming conventions, usually through macros that paste register and field tokens together.
- Hardware-facing consumers depend on register read/write/update helpers in the AMD GPU driver, typically after including the broader ASIC register headers under `sources/linux/drivers/gpu/drm/amd/include/asic_reg/`.
- The visible constants are part of a larger generated header guarded by `GMC_6_0_SH_MASK_H`, whose opening and closing lines are outside this range.
- The field names encode hardware concepts from the GMC memory controller, memory sequencer, PHY, and RPB blocks; exact semantic validation requires the ASIC register database or hardware documentation, not just this chunk.

## Risks And Invariants

- The primary invariant is exact fidelity to the generated hardware register map. A single wrong mask or shift can silently program the wrong bitfield and produce memory training, power, timing, or arbitration failures.
- Mask/shift pairs must remain paired by exact macro stem. In this chunk the pair count is balanced overall, but the requested boundaries split register groups: the first visible register lacks its earlier `VALUE0`, `VALUE1`, and `VALUE2_MASK` lines, and the final visible register continues after line 9120.
- Repeated structures are intentional. The `MC_IO_DEBUG_UP_*` block exposes 160 repeated four-byte debug registers, and many D0/D1 or LP/non-LP blocks reuse identical field layouts. Duplicate masks are not evidence of duplication bugs by themselves.
- Token names are part of the API. Changing suffix order, channel/instance identifiers, or spelling breaks token-pasting consumers even when the numeric value is unchanged.
- Some register families interleave related macros rather than strictly grouping all fields in semantic order; validators should key on macro stems and suffixes, not line proximity alone.
- Full-width masks such as `0xffffffffL` appear for data/status/counter words. Consumers must not assume every field is narrower than 32 bits.
- Hardware power-management, training, and PHY-control fields are high-risk because incorrect values can affect memory link stability, resume paths, or GPU initialization.

## Unresolved Cross-Chunk References

- Lines before 4471 contain the beginning of `MC_IO_DEBUG_DQB2L_OFSCAL_D0`; this chunk starts at `VALUE2__SHIFT`, so the earlier `VALUE0`, `VALUE1`, and `VALUE2_MASK` definitions are outside the range.
- Lines after 9120 contain the remainder of `MC_SEQ_TRAIN_WAKEUP_MASK`, including the `D0_DATA_FIFO_READY_WAKEUP__SHIFT` pair completion and later wakeup mask fields.
- The matching GMC 6.0 offset header and any base-address definitions are outside this chunk, so absolute register addresses cannot be resolved here.
- Driver code that consumes these masks is outside the chunk; this report infers usage from the generated AMD register-header convention.
- The authoritative generator or register database for GMC 6.0 is not visible in this slice, so unusual masks, reserved fields, and ordering choices cannot be independently proven from this chunk alone.
