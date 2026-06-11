# Research: sources/bpf-next/drivers/gpu/drm/i915/vlv_iosf_sb.h

Source group: `group-001696-9468b903fc80`
Grouped report: `Docs/researches/groups/group-001696-9468b903fc80_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/vlv_iosf_sb.h`
Public interface for IOSF sideband access on VLV/CHV. Defines `enum vlv_iosf_sb_unit`, lifecycle hooks, locking APIs, and read/write entrypoints. Integration role is to force callers into an explicit get/put critical section around MMIO sideband transactions. Study note: `GPIO` remains defined despite `unit_to_port()` returning `0` with a FIXME, signaling an intentionally unsupported/unused lane.
