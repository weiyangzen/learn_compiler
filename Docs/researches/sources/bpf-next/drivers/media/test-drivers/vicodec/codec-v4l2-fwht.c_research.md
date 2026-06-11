# Research: sources/bpf-next/drivers/media/test-drivers/vicodec/codec-v4l2-fwht.c

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vicodec/codec-v4l2-fwht.c`
- Purpose: V4L2-facing wrapper that maps V4L2 pixel formats and stream headers onto the raw FWHT codec.
- Key symbols: `v4l2_fwht_pixfmts[]`, `prepare_raw_frame()`, `v4l2_fwht_encode()`, `v4l2_fwht_decode()`, lookup helpers `v4l2_fwht_find_pixfmt()` / `find_nth_fmt()`.
- Integration/risk/study notes: translates packed/planar RGB/YUV/HSV layouts into `fwht_raw_frame` component pointers and populates `fwht_cframe_hdr`; decode path validates magic/version/dimensions exactly and does not handle resolution changes itself; layout pointer math is central study material because encoder/decoder correctness depends on it.
