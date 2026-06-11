# Research: sources/bpf-next/drivers/gpu/drm/i915/display/skl_prefill.h

Source group: `group-001669-cf7734d3cdb2`
Grouped report: `Docs/researches/groups/group-001669-cf7734d3cdb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/skl_prefill.h`
- Purpose: API and context structure for prefill calculations.
- Important symbols/configuration: `struct skl_prefill_ctx` splits `.16 scanline` prefill terms from `.16 adjustment factors`; exports initialization plus minimum-guardband/CDCLK and vblank-shortness queries.
- Dependencies: only forward-declares `intel_crtc_state`.
- Integration role: shared context container used by VRR guardband code and potentially watermark/CDCLK decision logic.
- Risks: callers must respect the fixed-point convention; values are not plain integers.
- Study notes: the struct layout mirrors the computation stages in `skl_prefill.c`, which makes it useful for debugging intermediate terms.
