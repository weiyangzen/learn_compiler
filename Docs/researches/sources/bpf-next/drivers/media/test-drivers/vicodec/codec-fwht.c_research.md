# Research: sources/bpf-next/drivers/media/test-drivers/vicodec/codec-fwht.c

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vicodec/codec-fwht.c`
- Purpose: core FWHT codec implementation: block transform, quantization, RLE, plane/frame encode/decode.
- Key symbols: `rlc()/derlc()`, `fwht()/fwht16()/ifwht()`, `quantize_*`, `dequantize_*`, `encode_plane()`, `decode_plane()`, `fwht_encode_frame()`, `fwht_decode_frame()`, plus `zigzag`, `quant_table`, `quant_table_p`.
- Integration/risk/study notes: operates on `struct fwht_raw_frame`/`fwht_cframe` from `codec-fwht.h` and is format-agnostic at plane level; callers must supply padded coded dimensions/strides; visible risk points include uncompressed decode path ignoring `dst_step` in `decode_plane()`, and the compression path’s duplicate-block packing plus fallback-to-raw path being fairly intricate and easy to break.
