# Chunk Research: chunk_eade15da1103_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_4_1_sh_mask.h`
Line range: 8507-10252

## Scope

This chunk is the tail section of the BIF 4.1 shift/mask header. It contains only C preprocessor `#define` constants for hardware register bit masks and bit shifts; there are no functions, types, structs, enums, storage definitions, or executable statements. The chunk also includes the final `#endif /* BIF_4_1_SH_MASK_H */`.

The visible definitions cover the end of PB0 PIF per-lane fields, the PB1 PIF register field set, and final global BIF/RFE reset, power, clock, lane counter, and impedance calibration controls.

## APIs And Data Defined

- The API surface is macro-only. Each field is exposed as a pair named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- The chunk starts in the middle of `PB0_PIF_PDNB_OVERRIDE_3`; line 8507 begins at `TX_PDNB_OVERRIDE_EN_3`, while the preceding chunk contains earlier fields for the same register group.
- `PB0_PIF_PDNB_OVERRIDE_3..15` define per-lane TX/RX powerdown override enable/value fields, RX enable override fields, and TX/RX power override fields. Lane 3 is partial in this chunk; lanes 4-15 are complete here.
- `PB0_PIF_SEQ_STATUS_0..15` define per-lane sequencer status bits for calibration, RX detect, L1/L0s/L0 transitions, speed change, and phase.
- `PB1_PIF_SCRATCH`, `PB1_PIF_HW_DEBUG`, and `PB1_PIF_TXPHYSTATUS` expose scratch, 16 one-bit hardware debug fields, and 16 one-bit TX PHY status fields.
- `PB1_PIF_PRG0..7` expose programmable timing fields such as RX-detect sample time, PLL ramp-up time, service step delays, speed-change delays, and LS2 exit time.
- `PB1_PIF_CNTL`, `PB1_PIF_CNTL2`, `PB1_PIF_PAIRING`, `PB1_PIF_SC_CTL`, and `PB1_PIF_SC_CTL2` expose PIF control, lane pairing, sequence-control, and per-lane serial-config disable fields.
- `PB1_PIF_PWRDOWN_0..3` define power-state, PLL ramp-up, clock-gating, and PLL power override fields for grouped powerdown controls.
- `PB1_PIF_PDNB_OVERRIDE_0..15` and `PB1_PIF_SEQ_STATUS_0..15` mirror the PB0-style per-lane override and sequencer-status macro families for PB1.
- Final BIF/RFE groups include snoop control, warm/soft/imp resets, client/master soft-reset triggers, powerdown command/status, master command timeout status, MMCFG routing, impedance override/control/readback, continuous calibration period, OBFF/refclock/lane-counter controls, reset enables, TX clock switching timers, BACO misc bits, reset status/control, and RFE misc access-mode bits.

## Control Flow

There is no direct control flow in this range. Runtime behavior is provided by driver code that includes this header and uses these masks/shifts during register reads, writes, polling, and read-modify-write sequences.

The implied control paths are hardware state-machine oriented:

- PIF sequence status macros let consumers test whether each lane is in calibration, RX detect, L1/L0 transition, speed change, or a phase value.
- PIF override macros let consumers force TX/RX powerdown, RX enable, TX power, and RX power values on a lane-by-lane basis.
- PB1 control and programmable timing macros configure RX detect, PLL ramp-up, LS2 exit, service delays, speed-change delays, lane pairing, PLL binding, FIFO resets, and staggered RX behavior.
- Reset and powerdown macros configure which BIF/RFE clients or masters reset or power down, then let consumers observe status and timeout bits.
- Impedance calibration macros configure sampling windows, thresholds, force/reset behavior, RX/TX adjust values, lock/readback bits, ambiguity flags, and calibration completion status.

## State And Data Effects

- The chunk itself has no C state and causes no side effects at compile time except defining macro names.
- The macros describe mutable hardware register state. Writes through these fields can affect PCIe/BIF link training, lane power state, PLL power, RX detection, refclock behavior, reset propagation, function-level reset handling, and analog impedance calibration.
- Read-only or status-like fields visible in naming include sequence status, TX PHY status, powerdown status, master timeout status, reset-done status, impedance lock/readback/ambiguity bits, and calibration done.
- Enable/value pairs are common. For example, override fields typically require an `*_OVERRIDE_EN_*` bit plus an associated `*_OVERRIDE_VAL_*` field; using only one side can leave hardware-controlled behavior unchanged or force an unintended value.
- Several fields are per-lane or per-lane-pair. Correct state interpretation depends on matching the lane suffix in the macro name to the lane or lane group addressed by the corresponding register.

## Dependencies

- This header depends on its companion register-address header for register offsets. The macros here name fields but do not provide addresses or accessors.
- Consumers generally depend on AMDGPU register helper macros or functions that combine masks and shifts into register values and perform MMIO access.
- The field names depend on generated AMD ASIC register naming conventions: `PB0`/`PB1` distinguish PIF instances, suffixes `0..15` identify lanes, and `_pd`/`_pu` distinguish pull-down and pull-up impedance TX controls.
- The final `#endif` closes an include guard that begins outside this chunk, so this range is not a standalone header fragment.

## Risks And Invariants

- Boundary risk: the chunk starts mid-register group at `PB0_PIF_PDNB_OVERRIDE_3`; a merged report must combine this with the previous chunk for the full lane-3 override field set.
- Macro naming is the contract. Renaming or changing case can break generated driver code or hand-written callers that reference exact register-field names.
- Mask/shift pairs must stay aligned. A wrong shift for a correct mask, or vice versa, silently corrupts register programming.
- Repeated per-lane families are easy to edit incorrectly. Lane suffixes, bit positions, and PB0/PB1 instance prefixes must remain consistent.
- Many fields control reset, power, PLL, refclock, RX detect, and impedance behavior. Incorrect writes can destabilize PCIe link training, prevent device wake/reset completion, or miscalibrate analog PHY settings.
- Some masks intentionally leave gaps or reserved bits. Consumers must preserve unrelated bits during read-modify-write operations rather than assigning whole registers from these field masks alone.
- `BIF_RESET_EN` packs many reset enables and delay selectors into one register. Combining function-level reset enables, global reset enables, and delay fields without understanding hardware sequencing is high risk.

## Unresolved Cross-Chunk References

- The beginning of `PB0_PIF_PDNB_OVERRIDE_3` is before line 8507.
- Earlier PB0 control, pairing, powerdown, programmable timing, and status definitions are outside this chunk.
- The register offset definitions for every macro group are in companion headers outside this file range.
- Actual consumers that read/write these fields are outside this header; this chunk alone does not show which fields are programmed by AMDGPU for BIF 4.1 hardware.
- Hardware reset, power, and impedance sequencing rules are not documented in this macro-only chunk and must be inferred from surrounding driver code or ASIC register specifications.
