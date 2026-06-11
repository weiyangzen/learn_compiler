# Research: sources/bpf-next/drivers/gpu/drm/radeon/dce6_afmt.h

Source group: `group-001776-096d25bf27a4`
Grouped report: `Docs/researches/groups/group-001776-096d25bf27a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/dce6_afmt.h`
Purpose: private header for the DCE6 AFMT implementation, exposing the helper surface needed by the rest of the Radeon display/audio stack.

Important symbols/configuration:
- Forward declarations for DRM and Radeon types keep the header lightweight.
- Declares endpoint accessors, SAD/speaker/latency writers, pin selection, and HDMI/DP DTO programming helpers.

Dependencies:
- Assumes consumers already have integer and Radeon/DRM type definitions available from broader driver includes.

Integration role:
- Defines the intended externally callable DCE6 AFMT API without exposing internal pin-scanning details.

Risks:
- The `.c` file contains non-static helpers not declared here, notably `dce6_audio_get_pin()` and `dce6_audio_enable()`. If other translation units need them, this omission would force ad hoc declarations or indicate incomplete API surfacing.
- Minimal includes reduce compile coupling but make the header sensitive to include-order assumptions.

Study notes:
- This header is intentionally small; most behavior is encoded in the `.c` file rather than via macros or inline helpers.
- Comparing declared functions with the implementation is useful for spotting which routines are meant as public backend hooks versus local support code.
