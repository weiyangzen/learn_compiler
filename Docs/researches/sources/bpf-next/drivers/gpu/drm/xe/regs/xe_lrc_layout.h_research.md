# Research: sources/bpf-next/drivers/gpu/drm/xe/regs/xe_lrc_layout.h

Source group: `group-001831-ef78c693cc9f`
Grouped report: `Docs/researches/groups/group-001831-ef78c693cc9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/regs/xe_lrc_layout.h`
- Purpose: symbolic indices for fields inside logical ring context (LRC) images and indirect context state blocks.
- Important symbols: `CTX_*` offsets for ring pointers, timestamps, PDPs, interrupt report pointers, and indirect context fields.
- Dependencies: none beyond compile-time use; values are plain constants.
- Integration role: used when building/parsing context state images submitted to hardware.
- Risks: these are not byte offsets but slot-like indices (`+ 1` pattern), so misuse as raw bytes would be wrong. No type safety.
- Study notes: distinguish primary context image offsets from `INDIRECT_CTX_*` offsets.
