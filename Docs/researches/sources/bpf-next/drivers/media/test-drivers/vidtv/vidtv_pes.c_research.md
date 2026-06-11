# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_pes.c

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_pes.c`
- Purpose: wraps encoder access units in PES headers and fragments them into MPEG-TS packets, optionally inserting PCR and stuffing.
- Key symbols: `vidtv_pes_h_get_len()`, `vidtv_pes_write_pts_dts()`, `vidtv_pes_write_h()`, `vidtv_pes_write_ts_h()`, `vidtv_pes_write_into()`, `PRIVATE_STREAM_1_ID`.
- Integration/risk/study notes: depends on `vidtv_common` safe writers and TS helpers; `S302M` is special-cased to `private_stream_1`; visible risk: `pes_header.length` is always set from AU size even though the header comment says values above `65536` should become zero, so very large PES payloads are not handled per the stated rule.
