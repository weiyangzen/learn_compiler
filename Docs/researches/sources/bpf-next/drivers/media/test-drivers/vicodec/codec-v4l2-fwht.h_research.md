# Research: sources/bpf-next/drivers/media/test-drivers/vicodec/codec-v4l2-fwht.h

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vicodec/codec-v4l2-fwht.h`
- Purpose: public-ish interface between `vicodec-core.c` and the FWHT V4L2 wrapper.
- Key symbols: `struct v4l2_fwht_pixfmt_info`, `struct v4l2_fwht_state`, encode/decode prototypes, format lookup helpers.
- Integration/risk/study notes: state bundles negotiated geometry, colorspace metadata, GOP/QP controls, ref-frame storage, parsed header, and compressed-frame buffer; this header is the main glue between queue negotiation and codec execution.
