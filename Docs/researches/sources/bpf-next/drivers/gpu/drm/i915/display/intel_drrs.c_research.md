# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_drrs.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_drrs.c`
Implements DRRS state switching, idleness tracking, and debugfs controls for internal panels. Core symbols are `intel_drrs_activate()/deactivate()`, `intel_drrs_invalidate()/flush()`, delayed downclock work, `busy_frontbuffer_bits`, and the distinction between pipeconf-based vs M/N-based switching depending on transcoder capability. Integration is with frontbuffer tracking, atomic CRTC state, joiner pipes, and debugfs; risks are concurrency/order sensitivity around `crtc->drrs.mutex`, delayed work cancellation, and manual debugfs toggles waiting on `commit->hw_done`.
