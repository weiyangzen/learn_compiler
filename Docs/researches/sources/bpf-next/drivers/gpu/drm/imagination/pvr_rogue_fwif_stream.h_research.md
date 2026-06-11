# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_stream.h

Source group: `group-001699-e34e595d1199`
Grouped report: `Docs/researches/groups/group-001699-e34e595d1199_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_rogue_fwif_stream.h`
- Purpose: documents and defines the “stream” submission extension-header format used to carry BRN/ERN-dependent command parameters alongside a fixed main stream.
- Important symbols: extension-header bit layout macros (`PVR_STREAM_EXTHDR_TYPE_SHIFT/MASK`, continuation/data masks), header type IDs for geometry/fragment/compute, and valid-bit definitions like `PVR_STREAM_EXTHDR_GEOM0_BRN49927`.
- Dependencies/integration: standalone macro header; serves as encoding metadata for parsers/builders of streamed command payloads.
- Risks/study notes: the header comments are the main value here, especially alignment and override semantics when parameters appear in both main and extension streams. The current “VALID” masks are selective; e.g. `FRAG0_VALID` includes only `BRN49927`, not every defined bit, so producers/validators must not assume all declared bits are currently accepted.
