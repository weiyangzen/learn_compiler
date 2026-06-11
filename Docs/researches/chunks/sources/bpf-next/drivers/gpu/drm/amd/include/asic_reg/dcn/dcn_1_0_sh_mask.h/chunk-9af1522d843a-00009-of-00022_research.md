## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_1_0_sh_mask.h`

This chunk is a register bitfield definition table for DCN 1.0 display hardware. It contains only preprocessor macros, mainly `__SHIFT` and `__MASK` pairs, grouped by `addressBlock` comments. The file’s purpose in the visible region is to provide the compile-time bit layout for display pipeline MMIO registers so driver code can pack/unpack fields without hardcoding literal bit positions.

Important visible symbol families:
- `ABM1_*`: adaptive backlight management histogram/result registers and `ABM1_BL_MASTER_LOCK`.
- `FMT[0-5]_*`: formatter instances with clamp ranges, dynamic expansion, pixel encoding/subsampling, truncation/dither controls, random seeds, stereo width, and `MAP420` memory power control.
- `OPPBUF[0-5]_*`, `OPP_PIPE[0-5]_*`, `OPP_PIPE_CRC[0-5]_*`: output pixel processor buffering, clock/bypass control, and CRC measurement control/results.
- `OPP_TOP_*`: top-level OPP clock-gating/status bits.
- `DC_PERFMON17_*`: display performance counter/perfmon control/state/value registers.
- `ODM[0-5]_*`: OPTC input mux/clock/underflow control for output data merger paths.
- `OTG0_*` and partial `OTG1_*`: timing-generator programming, sync/blanking windows, stereo/interlace/test-pattern control, interrupts, CRC windows/results, global sync/update-lock, DRR, GSL, and misc status.

Dependencies and integration role:
- These macros are not standalone logic; they are consumed by ASIC-specific display driver code that already knows the register addresses.
- The naming convention implies use alongside register access helpers that do read-modify-write operations based on `(value << SHIFT) & MASK`.
- The repeated per-instance blocks (`FMT0`..`FMT5`, `OTG0`..`OTG1` partial, etc.) show how one driver implementation can target multiple hardware lanes/pipes by swapping register base/instance while reusing the same field semantics.

Risks visible from the chunk:
- This is hardware-ABI-sensitive data: any wrong mask/shift silently programs the wrong register bits.
- Cross-generation misuse is a real hazard; these constants are specific to `dcn_1_0`.
- The heavy repetition across instances makes copy/paste or generation drift hard to spot in review.
- Many fields expose pending/double-buffer/lock state (`*_UPDATE_PENDING`, `*_DOUBLE_BUFFER_*`, `*_MASTER_UPDATE_LOCK`), so callers must respect hardware sequencing rather than just writing values.
- Power/clock/reset bits (`*_CLOCK_EN`, `*_CLOCK_ON`, `*_SOFT_RESET`, `*_PWR_*`) suggest ordering dependencies that are not encoded here.

Study notes:
- Read by block, not linearly. The `addressBlock:` comments are the real structure.
- The macro pattern is consistent: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `FMT*` covers output formatting quality/encoding; `OPP*` covers output pipe/buffering; `ODM*` covers input muxing; `OTG*` covers timing generation and most display-visible behavior.
- `OTG0` is the densest section in this chunk and likely central to mode timing, vblank/vsync events, CRC capture, stereo, DRR, and update-lock behavior.
- The chunk ends mid-`OTG1`; treat it as a partial view only.
