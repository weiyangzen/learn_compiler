# Research: sources/bpf-next/tools/perf/util/hisi-ptt-decoder/hisi-ptt-pkt-decoder.h

Source group: `group-004553-68870d054020`
Grouped report: `Docs/researches/groups/group-004553-68870d054020_research.md`

## `sources/bpf-next/tools/perf/util/hisi-ptt-decoder/hisi-ptt-pkt-decoder.h`
- Purpose: shared constants and API for HiSilicon PTT packet decoding.
- Important symbols/config: `HISI_PTT_8DW_CHECK_MASK`, `HISI_PTT_IS_8DW_PKT`, `HISI_PTT_FIELD_LENTH`, `enum hisi_ptt_pkt_type`, and `hisi_ptt_pkt_size[]` encode packet classification and lengths; `hisi_ptt_pkt_desc()` is the exported formatter.
- Dependencies/integration: included by `hisi-ptt.c` and the decoder C file; packet-size table is used to trim and step through AUX payloads.
- Risks/study notes: `hisi_ptt_pkt_size[]` is a non-`const` global in a header, so every including translation unit gets its own definition under current C rules; that is workable for `static`, but it also means size changes here directly affect dump-loop behavior.
