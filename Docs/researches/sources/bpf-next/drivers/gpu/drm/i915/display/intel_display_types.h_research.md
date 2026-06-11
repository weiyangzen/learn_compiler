# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_types.h

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_types.h`
- Purpose: core type hub for the display subsystem. It defines the major runtime and atomic state objects: framebuffer/view, encoder/connector/panel/HDCP/DP, plane/CRTC state, watermark state, PSR/PPS, flip queues, and many conversion helpers.
- Important details: the file is the shared contract between most display modules, with large callback tables in `struct intel_encoder`/`struct intel_plane`, dual `uapi` vs `hw` state in atomic structs, and `_Generic`-based `to_intel_display()` conversions. Risks/study notes: this is state-dense and generation-heavy code, so invariants are easy to break; when studying it, separate “userspace requested state” from “derived/programmed HW state” and treat the inline conversion/accessor helpers as part of the subsystem ABI.
