# Research: sources/bpf-next/drivers/media/test-drivers/vicodec/codec-fwht.h

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vicodec/codec-fwht.h`
- Purpose: shared ABI for the internal FWHT codec stream/header and in-memory frame structures.
- Key symbols: `FWHT_MAGIC1`, `FWHT_MAGIC2`, `vic_round_dim()`, `struct fwht_cframe_hdr`, `struct fwht_cframe`, `struct fwht_raw_frame`, frame flag bits such as `FWHT_FRAME_PCODED` and `FWHT_*_UNENCODED`.
- Integration/risk/study notes: documents the compressed format layout and endian rules; this is the contract between vicodec frontend code and the codec core, and effectively part of the visible binary format.
