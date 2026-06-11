# Research: sources/bpf-next/drivers/gpu/drm/radeon/dce6_afmt.c

Source group: `group-001776-096d25bf27a4`
Grouped report: `Docs/researches/groups/group-001776-096d25bf27a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/dce6_afmt.c`
Purpose: DCE6+ AFMT/audio endpoint support. It generalizes the older DCE3 audio path to multiple endpoint pins, adds synchronized indexed register access, and handles HDMI/DP DTO programming including a DCE8-specific DP clock quirk.

Important symbols/configuration:
- Indexed endpoint accessors:
  - `dce6_endpoint_rreg()`
  - `dce6_endpoint_wreg()`
  Both serialize access with `rdev->end_idx_lock`.
- Pin discovery/routing:
  - `dce6_afmt_get_connected_pins()`
  - `dce6_audio_get_pin()`
  - `dce6_afmt_select_pin()`
- Sink capability programming:
  - `dce6_afmt_write_latency_fields()`
  - `dce6_afmt_hdmi_write_speaker_allocation()`
  - `dce6_afmt_dp_write_speaker_allocation()`
  - `dce6_afmt_write_sad_regs()`
- Control/clocking:
  - `dce6_audio_enable()`
  - `dce6_hdmi_audio_set_dto()`
  - `dce6_dp_audio_set_dto()`

Dependencies:
- Includes `dce6_afmt.h`, Radeon/audio headers, `sid.h`, DRM encoder lists, and uses `ASIC_IS_DCE8()` plus `radeon_audio_decode_dfs_div()`.

Integration role:
- Serves as the AFMT helper layer for newer display engines where audio endpoints are multiplexed per digital encoder/pin.
- It is the glue between DRM encoder objects, Radeon DIG encoder private state, and AZ codec endpoint registers.

Risks:
- Endpoint register access depends on correct locking; the indexed register window is shared mutable state.
- `dce6_audio_get_pin()` finds a free connected pin by scanning encoders, but there is no reservation protocol here; exclusivity is external.
- Many helpers silently return if `dig`, `afmt`, or `pin` is missing, which avoids crashes but can hide configuration bugs.
- DCE8 DP DTO programming adjusts the clock using a dentist divider; bad divider decode would misclock audio.

Study notes:
- Key generational change from DCE3: per-pin programming replaces hardcoded endpoint 0.
- `dce6_endpoint_wreg()` differs by ASIC family:
  - DCE8 writes raw register indices
  - earlier DCE6/7 paths need `AZ_ENDPOINT_REG_WRITE_EN | AZ_ENDPOINT_REG_INDEX(reg)`
