## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a partial view of an AMD DCN 3.2.0 register shift/mask header. It defines C preprocessor constants for bitfield extraction and programming of display controller registers, mostly Output Timing Generator (`OTG`) blocks and some OPTC/ODM/HPD-related registers.

Important visible symbol families:

- `OTG1_*`, `OTG2_*`, `OTG3_*`: repeated per-pipe register bitfield definitions for timing, sync, trigger, CRC, stereo, dynamic refresh rate, global sync, update-lock, interrupt, and status control.
- `*_SHIFT` macros define the bit offset for a field.
- `*_MASK` macros define the bit mask, usually 32-bit constants with `L` suffix.
- Repeated timing masks use 15-bit fields such as `0x00007FFFL` and high-half fields such as `0x7FFF0000L`.
- Full-width fields appear for DTO and spare registers, e.g. `OTG*_OTG_M_CONST_DTO0__OTG_M_CONST_DTO_PHASE_MASK 0xFFFFFFFFL`.

Key configuration areas visible:

- Horizontal/vertical timing: `OTG*_OTG_H_TOTAL`, `H_BLANK_START_END`, `H_SYNC_A`, `V_TOTAL`, `V_BLANK_START_END`, `V_SYNC_A`.
- Variable refresh / DRR: `OTG*_OTG_V_TOTAL_MIN/MAX/MID`, `OTG*_OTG_DRR_TIMING_INT_STATUS`, `OTG*_OTG_DRR_CONTROL`, `OTG*_OTG_DRR_TRIGGER_WINDOW`.
- Triggering and synchronization: `OTG*_OTG_TRIGA_CNTL`, `TRIGB_CNTL`, manual trigger registers, `GSL_*`, `GLOBAL_SYNC_STATUS`.
- Update coordination: `OTG*_OTG_UPDATE_LOCK`, `DOUBLE_BUFFER_CONTROL`, `MASTER_UPDATE_LOCK`, `GLOBAL_CONTROL0-4`, `VUPDATE_KEEPOUT`.
- Diagnostics/readback: `OTG*_OTG_STATUS`, `STATUS_POSITION`, frame counters, CRC control/data/window registers, pixel readback registers.
- Power/clock/misc: `OTG*_OTG_CLOCK_CONTROL`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_PWR_CTRL`, `ODM_MEM_PWR_STATUS`, spare registers.
- HPD begins at the end with `HPD0_DC_HPD_INT_STATUS`, but the chunk cuts off before the full field set is visible.

Dependencies are implicit: this header does not declare functions or types in the visible chunk. It is intended to be consumed by AMD DRM display driver code that reads/writes memory-mapped registers through register access helpers. The naming convention strongly couples these macros to matching address definitions and higher-level register programming tables elsewhere, but those files are not visible here.

Integration role: this file provides the ABI-level bit layout for DCN hardware registers. Driver code can combine a register address with these masks/shifts to update individual hardware fields without hard-coding bit positions. The repeated `OTG1`/`OTG2`/`OTG3` blocks allow the same logical operation to be applied to different display timing generator instances.

Risks and cautions:

- This chunk starts and ends mid-file; the first visible line is truncated and the final `HPD0_DC_HPD_INT_STATUS__DC_HPD_SENSE_MASK` definition is incomplete.
- Manual edits are risky: a wrong mask or shift can program hardware incorrectly, causing display timing, interrupt, CRC, or power-management failures.
- Repeated per-OTG blocks look mechanically generated; inconsistencies between `OTG1`, `OTG2`, and `OTG3` should be treated as suspicious unless hardware-specific differences are documented elsewhere.
- Some fields are status/clear/ack bits; code using them must distinguish read-only status from write-one-clear or enable bits based on register semantics not present in this chunk.

Study notes: read these macros as a hardware map, not application logic. For each register, pair `FIELD__SHIFT` with `FIELD_MASK`; extract with `(value & MASK) >> SHIFT`, and set by clearing `MASK` then OR-ing `(field << SHIFT) & MASK`. The repeated OTG sections are the main pattern to understand before following driver code that programs timing, vblank/vupdate windows, global sync locks, CRC capture, and DRR behavior.
