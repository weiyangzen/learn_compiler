# Research: sources/bpf-next/drivers/gpu/drm/i915/gvt/display_helpers.h

Source group: `group-001685-010320ddb8cd`
Grouped report: `Docs/researches/groups/group-001685-010320ddb8cd_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/display_helpers.h`
- Purpose: adapter macros around newer display helper APIs used by the older GVT code.
- Important symbols/config: `DISPLAY_MMIO_BASE`, `INTEL_DISPLAY_DEVICE_PIPE_OFFSET`, `INTEL_DISPLAY_DEVICE_TRANS_OFFSET`, `INTEL_DISPLAY_DEVICE_CURSOR_OFFSET`, and `gvt_for_each_pipe`.
- Dependencies/integration: includes `display/intel_gvt_api.h`; lets GVT continue using familiar register macros while routing through display-device helper functions.
- Risks/study notes: the `#FIXME` is significant: some GVT call sites pass a transcoder where `TRANSCONF()` is pipe-based, and the current cast relies on `TRANSCODER_A..D` matching `PIPE_A..D`; `TRANSCODER_EDP` remains a known exception.
