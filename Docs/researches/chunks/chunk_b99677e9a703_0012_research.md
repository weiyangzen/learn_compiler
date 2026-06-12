# Chunk Research: chunk_b99677e9a703_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 24356-26573

## Scope

This chunk is a middle slice of the generated DCN 3.5.0 shift/mask header. It contains C preprocessor constants only: no functions, structs, enums, executable statements, include directives, or include-guard boundaries are visible in the requested range.

The visible range starts inside `DC_I2C_READ_REQUEST_INTERRUPT`, after the shift definitions and DDC1 masks, and ends inside `VPG0_VPG_MPEG_INFO0`, before that register's last two masks. Complete visible groups cover DIO scratch/power/link controls, HPD0-HPD4 hotplug-detect fields, `DC_PERFMON16`, DP AUX0-AUX4 register fields, and the start of VPG0 generic-packet metadata fields.

## APIs And Data Defined

- The API surface is a generated macro namespace of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- `__SHIFT` macros define the field bit offset within a 32-bit hardware register.
- `_MASK` macros define the field bit mask as hexadecimal literals with an `L` suffix.
- These macros pair with same-named register offsets from the matching DCN 3.5.0 offset header and are consumed by register read/modify/write helpers and register-table macros elsewhere in AMD display code.
- This chunk contains 2,218 visible `#define` lines.

Major visible register families:

- `DC_I2C_READ_REQUEST_INTERRUPT`: DDC2-DDC6 and DDCVGA read-request occurrence, interrupt, acknowledge, mask bits, plus global acknowledge-enable and interrupt-type masks. The matching shifts and DDC1 masks are before the chunk.
- `DIO_*`: scratch registers `DIO_SCRATCH0` through `DIO_SCRATCH7`; DisplayPort ALPM wake status for DIGA-DIGG; DIO memory power status/control/light-sleep force fields; DIO power-management reset/busy bits; HDMI Rx status timer fields; and link encoder-selection fields for `DIO_LINKA_CNTL` through `DIO_LINKF_CNTL`.
- `HPD0_*` through `HPD4_*`: repeated hotplug-detect interrupt status/control, HPD timer/enable control, fast-train delay/enable, and connect/disconnect debounce filter fields. HPD5 is not visible in this chunk.
- `DC_PERFMON16_*`: performance counter selection/control, counter state selection for counters 0-7, perfmon run/report/control state, interrupt status/ack bits, current value low/high, and read selection fields.
- `DP_AUX0_*` through `DP_AUX4_*`: five repeated AUX channel field sets covering channel enable/reset/control, software transaction control, register arbitration, interrupt control, software and link-service status/data windows, DPHY TX/RX timing/status, GTC sync control/error/controller/status, and AUX PHY wake control.
- `VPG0_*`: generic packet access/data bytes, frame-update and immediate-update bits for generic slots 0-14 with matching pending bits, generic lock/conflict status, VPG/GSP memory power state, ISRC access/data bytes, and the first half of MPEG info0 fields.

## Control Flow

There is no runtime control flow in this range. The macros influence runtime behavior only when included by C code that builds field updates for MMIO registers.

Typical consuming flow:

1. A DCN 3.5 display source includes this `*_sh_mask.h` header and the matching `dcn_3_5_0_offset.h`.
2. Register helper macros paste a symbolic register and field name into `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
3. The helper clears the masked bits, shifts the caller's value by the shift constant, masks it, and writes the resulting 32-bit value to the MMIO register identified by the offset header.
4. Status paths read a register and use the same mask/shift pair to extract interrupt, state, byte-count, pending, or error fields.

The control decisions themselves are outside this header, but wrong constants here can redirect branch decisions in consumers that poll HPD status, AUX completion/error bits, perfmon interrupt bits, GTC sync status, or VPG update-pending flags.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes.
- Its constants describe hardware register bit layout and are compile-time data.
- State affected by consumers includes DDC read-request interrupt acknowledgement/masking, DIO scratch and power-management registers, link-to-encoder selection, HPD interrupt/debounce/fast-train behavior, DC performance monitor configuration and interrupt status, DP AUX transaction state, AUX low-speed update state, AUX DPHY timing, AUX GTC sync lock/error state, AUX PHY wake handshakes, and VPG generic-packet update state.
- Many register families expose paired status and acknowledge bits in one register block, for example HPD interrupt ack/en bits, AUX software/link-service done/ack/mask bits, GTC sync error ack bits, perf counter interrupt status/ack bits, and VPG conflict clear.
- Repeated blocks are state-equivalent across instances but target distinct hardware channels: HPD0-HPD4, DP_AUX0-DP_AUX4, DIO_LINKA-DIO_LINKF, and DIGA-DIGG ALPM/power fields.

## Dependencies

- The matching register offset definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk supplies bit positions, not MMIO addresses.
- Consumers rely on AMD display register helper macros that combine `*_MASK` and `*__SHIFT` constants for read/modify/write operations.
- The DP AUX definitions are normally used with AUX/DDC/HPD logic in AMDGPU display code; actual transaction sequencing, timeout policy, and error handling are outside this generated header.
- HPD fields depend on IRQ/hotplug code that interprets `DC_HPD_INT_STATUS`, `DC_HPD_SENSE`, `DC_HPD_RX_INT_STATUS`, and the control ack/en bits.
- `DC_PERFMON16_*` fields depend on DC performance-monitor infrastructure that chooses event IDs, counted-value type, counter control selection, report count, and interrupt mode.
- VPG0 fields depend on generic stream-packet programming code that writes indexed packet bytes and coordinates frame or immediate updates.

## Risks And Invariants

- Exact bit-layout fidelity is the main invariant. A changed shift or mask can silently write the wrong field in a hardware register.
- Shift and mask pairs must remain consistent. For each field, the mask must align with the bit position and width implied by the shift.
- Repeated instance blocks must remain structurally identical where the hardware is identical. HPD0-HPD4 and DP_AUX0-DP_AUX4 are copy-shaped blocks; an instance-specific typo would compile but target the wrong field semantics for one connector/AUX channel.
- Some fields intentionally share the same bit position and mask under different names, especially `AUX_SW_USE_AUX_REG_REQ`/`AUX_SW_PENDING_USE_AUX_REG_REQ` and `AUX_DMCU_USE_AUX_REG_REQ`/`AUX_DMCU_PENDING_USE_AUX_REG_REQ`. Duplicate-mask checks must treat these as aliases, not automatic errors.
- Several macros contain field names ending in `MASK`, producing names like `...__AUX_SW_DONE_MASK_MASK` and `...__DC_I2C_DDC2_READ_REQUEST_MASK_MASK`. This is expected for hardware fields named `*_MASK`.
- Status/ack/control bits often sit in the same register word. Consumers must use masked updates carefully to avoid acknowledging or clearing unrelated pending events.
- The requested range is not a standalone syntactic or semantic unit: it starts in the middle of one register field set and ends in the middle of another.
- Because this is a generated ASIC contract, manual edits should be treated as high risk unless validated against the original register database and existing DCN 3.5.0 driver behavior.

## Unresolved Cross-Chunk References

- Lines before 24356 contain the `DC_I2C_READ_REQUEST_INTERRUPT` shift definitions and DDC1 masks that pair with the DDC2-DDCVGA masks visible here.
- Lines after 26573 contain the remaining `VPG0_VPG_MPEG_INFO0` masks, the `VPG0_VPG_MPEG_INFO1` fields, subsequent VPG/AFMT/audio packet field blocks, and the eventual closing region of the header.
- HPD5 and possible later HPD-related fields are outside this chunk, so the full hotplug instance count cannot be confirmed from this range alone.
- DP_AUX5 or later AUX instances, if present for this ASIC, are outside the requested range.
- Register offsets, base indices, and absolute MMIO addresses are not visible here and must be resolved from the matching offset/base headers.
- The actual users of these masks and shifts are outside the chunk, so runtime expectations such as write-one-to-clear behavior, polling loops, and timeout/error policy must be verified in consumer source files.
