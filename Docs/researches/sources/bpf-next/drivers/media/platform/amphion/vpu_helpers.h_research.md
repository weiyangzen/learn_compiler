# Research: sources/bpf-next/drivers/media/platform/amphion/vpu_helpers.h

Source group: `group-002180-17f615d6b734`
Grouped report: `Docs/researches/groups/group-002180-17f615d6b734_research.md`

## `sources/bpf-next/drivers/media/platform/amphion/vpu_helpers.h`
- Purpose: exports helper APIs and a few inline stream-buffer primitives.
- Important symbols/config: `struct vpu_pair`, format/plane/stream-buffer helpers, color conversion APIs, profile/level translators, and inline `vpu_helper_step_walk()`/`vpu_helper_read_byte()`.
- Dependencies/integration: shared across frontends and RPC backends.
- Risks/study notes: header exposes KMP search prototypes not implemented in the visible subset, so that functionality lives elsewhere or is incomplete in this slice.
