# Chunk Research: chunk_a1e9f1281618_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 42111-44328

## Scope

This chunk is a generated DCN 3.5.0 register shift/mask header slice. It contains only preprocessor constants: `#define` macros for register field bit positions (`__SHIFT`) and masks (`_MASK`). It has no functions, structs, enums, executable statements, or local runtime control flow.

The range starts inside `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7`: the field shifts and the first two masks for that register are before line 42111, while the remaining masks begin this chunk. It then completes most of the `DP_SYM32_ENC3` secondary data packet, audio, metadata, video, CRC, memory-power, and spare field definitions. After that, it covers MPCC compositor instance controls for `MPCC0` through `MPCC3`, then MPCC output gamma/gamut programming blocks for `MPCC_OGAM0`, `MPCC_OGAM1`, `MPCC_OGAM2`, and the beginning through most of `MPCC_OGAM3`.

The chunk ends inside `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_30_31`: only `MPCC_OGAM_RAMB_EXP_REGION30_LUT_OFFSET__SHIFT` is visible at line 44328; the remaining shifts and masks for that register continue after the requested range.

## APIs And Data Defined

- Public API surface is generated C macro names of the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,218 visible `#define` lines: 1,105 shift macros and 1,113 mask macros. The mask count is higher because the chunk starts with trailing masks from `GSP_CONTROL7` and ends on an incomplete shift-only boundary for `MPCC_OGAM3` RAMB region 30/31.
- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` through `GSP_CONTROL14` expose generic secondary data packet scheduling fields: continuous video/idle transmission enables, one-shot trigger and position, double-buffer enable/pending, payload size, SOF reference, deadline-missed and pending status, and 16-bit transmission line number in the high halfword.
- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_CONTROL`, `SDP_AUDIO_CONTROL0/1`, and `SDP_METADATA_PACKET_CONTROL` define stream SDP enable/priority/CRC control, audio packet enables and mute/status bits, ASP concatenation sample-count limits, and metadata packet double-buffering, SOF reference, pending, and line-number fields.
- `DP_SYM32_ENC3_DP_SYM32_ENC_VID_*` defines MSA line scheduling, VBID compressed-stream flag timing, video stream enable/defer/status, panel replay tunneling optimization, CRC enable/results/status, memory power force/disable/state/default-low-power fields, and a full-width spare register.
- `MPCC0` through `MPCC3` define compositor plane routing and blend controls: top/bottom selection, OPP ID, MPCC mode, alpha blend mode, premultiplied alpha, overlap-only blend, background bits-per-component, bottom gain mode, global alpha/gain, stereo/field/frame mode controls, update lock selection/status, gains, background RGB/YCrCb values, OGAM memory power control, and idle/busy/disabled status.
- `MPCC_OGAM0` through `MPCC_OGAM2` are mostly complete in this range. Each instance defines OGAM mode/select/current state, LUT index/data/control, RAMA and RAMB piecewise-linear region start/end/base/slope/offset fields for B/G/R channels, region-pair LUT offsets and segment counts for regions 0-33, gamut remap coefficient format/mode, and two banks of 3x4 gamut remap matrix coefficients (`*_A` and `*_B`).
- `MPCC_OGAM3` is partial: the chunk covers OGAM control, LUT access, RAMA setup/regions through 32/33, RAMB start/end/offset, and RAMB regions 0/1 through the first shift of 30/31. Its gamut remap fields and the rest of RAMB region programming are outside this range.

## Control Flow

There is no runtime control flow in this chunk. These macros are compile-time constants consumed by AMD display register helpers and register tables.

The implied consuming flow is:

1. A DCN 3.5.0 display source includes this shift/mask header with the matching register offset header.
2. Register helper macros token-paste register and field names to obtain the corresponding `__SHIFT` and `_MASK` constants.
3. Read/modify/write helpers clear a masked field, shift a caller-provided value into position, and write the resulting MMIO register value.
4. Hardware state changes in the DP SYM32 encoder, MPCC compositor, MPCC output gamma LUT, gamut remap matrix, or memory power controls.

Instance repetition is part of the control contract. Consumers expect `MPCC0` through `MPCC3` to share the same field layout, and expect each `MPCC_OGAMn` block to follow the same LUT/RAMA/RAMB/gamut-remap pattern where the hardware instance is complete.

## State And Data Effects

- The header itself has no mutable state and performs no direct reads or writes.
- Consumers use the DP SYM32 fields to configure secondary packet transmission, audio SDP behavior, metadata packet timing, video stream enablement, panel replay optimization, CRC collection, and encoder memory power state.
- Consumers use MPCC fields to route top/bottom inputs, bind MPCCs to OPPs, configure blending and stereo modes, program background colors and gains, lock updates, and inspect idle/busy/disabled status.
- Consumers use MPCC OGAM fields to program output gamma LUT entries, select the active LUT/programming mode, define PWL region ranges and slopes for RAMA/RAMB, apply per-channel offsets, and program gamut remap matrices.
- Several visible fields represent hardware status or pending state, not ordinary writable configuration: examples include `GSP_TRIGGER_TRANSMISSION_DEADLINE_MISSED`, `GSP_TRIGGER_TRANSMISSION_PENDING`, `GSP_DOUBLE_BUFFER_PENDING`, `AUDIO_MUTE_STATUS`, `VID_STREAM_STATUS`, `CRC_VALID`, `MEM_PWR_STATE`, `MPCC_UPDATE_LOCKED_STATUS`, `MPCC_IDLE`, `MPCC_BUSY`, `MPCC_DISABLED`, and `*_CURRENT` mode/select fields.
- Many line-number and paired-coefficient fields share registers with unrelated control bits or neighbor fields. Correct consumers must preserve the non-target bits during updates.

## Dependencies

- The matching register-offset definitions are expected in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`; this chunk only gives field layout.
- Consumers depend on AMD display register access helpers such as generated register lists and `REG_GET`, `REG_SET`, `REG_UPDATE`, and multi-field update macros that combine offset, mask, and shift data.
- DP SYM32 encoder fields are likely consumed by DCN HPO DisplayPort stream/packet/video/audio programming code.
- MPCC and MPCC OGAM fields are likely consumed by DCN MPC/MPCC compositor and color-management code that programs blending, output gamma, and gamut remap state.
- Correct semantics also depend on the ASIC register database that generated this file. This chunk does not define reset values, access permissions, latch timing, write-one-to-clear behavior, or hardware side effects except where field names imply status/pending/current behavior.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A wrong mask or shift silently misprograms MMIO fields while still compiling.
- Shift/mask pairs must stay synchronized by register and field name. Boundary fragments in this chunk make automated pair counting misleading unless surrounding chunks are included.
- Repeated slot and instance layouts invite generator or copy/paste drift. `GSP_CONTROL8` through `GSP_CONTROL14`, `MPCC0` through `MPCC3`, and complete `MPCC_OGAM0` through `MPCC_OGAM2` should preserve identical field shapes across repeated hardware instances.
- Status/current/pending fields should not be treated as ordinary writable configuration by callers. Misuse can cause stale packet state interpretation, missed SDP updates, incorrect mute/status handling, or invalid MPCC readiness checks.
- Memory power fields can force or disable memory/power states for DP SYM32 and MPCC OGAM SRAM blocks. Incorrect writes can make dependent blocks unavailable or prevent low-power behavior.
- PWL RAMA/RAMB region fields are tightly coupled: start, start segment, start slope, start base, end base, end slope, offset, LUT offset, and segment count must be programmed consistently for each color channel and region pair.
- Gamut remap coefficient registers pack two 16-bit coefficients per 32-bit register. Callers must preserve the paired coefficient when updating only one field.
- The chunk lacks register offsets and hardware access attributes, so no safety can be inferred from these macros alone.

## Unresolved Cross-Chunk References

- `DP_SYM32_ENC3_DP_SYM32_ENC_SDP_GSP_CONTROL7` starts before this range. Its visible masks at lines 42111-42119 depend on shifts and two earlier masks from the previous chunk.
- Earlier `DP_SYM32_ENC3` fields before GSP control 7 are outside this chunk, so the full SYM32 encoder instance cannot be audited from this range alone.
- `MPCC_OGAM3_MPCC_OGAM_RAMB_REGION_30_31` continues after line 44328 with the remaining shifts and all masks.
- `MPCC_OGAM3` RAMB region 32/33 and likely gamut-remap coefficient format/mode/matrix fields also continue after this chunk.
- Actual call sites, register offset macros, base address tables, and helper macro definitions are outside this source range.
