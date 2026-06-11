# Research: sources/bpf-next/tools/perf/util/hisi-ptt-decoder/hisi-ptt-pkt-decoder.c

Source group: `group-004553-68870d054020`
Grouped report: `Docs/researches/groups/group-004553-68870d054020_research.md`

## `sources/bpf-next/tools/perf/util/hisi-ptt-decoder/hisi-ptt-pkt-decoder.c`
- Purpose: packet pretty-printer for HiSilicon PTT AUX trace payloads. It decodes and formats either 8DW or 4DW packet layouts for debug output.
- Important symbols/config: `union hisi_ptt_4dw` models DW0 bitfields; `hisi_ptt_pkt_desc()` dispatches to `hisi_ptt_8dw_kpt_desc()` or `hisi_ptt_4dw_kpt_desc()`; field-name tables drive textual labels; `hisi_ptt_print_pkt()` renders colored hex dumps.
- Dependencies/integration: used by the higher-level `hisi-ptt.c` AUXTRACE handler; depends on decoder header constants and `color_fprintf`.
- Risks/study notes: raw casts like `*(uint32_t *)(buf + pos)` and C bitfields make decoding layout/endianness-sensitive. This code is clearly aimed at diagnostic dumping, not a normalized packet parser.
