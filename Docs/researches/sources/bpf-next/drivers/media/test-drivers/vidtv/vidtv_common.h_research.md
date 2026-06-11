# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_common.h

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_common.h`
- Purpose: tiny shared constants/util declarations for vidtv timing and safe writes.
- Key symbols: `CLOCK_UNIT_90KHZ`, `CLOCK_UNIT_27MHZ`, `VIDTV_SLEEP_USECS`, `VIDTV_MAX_SLEEP_USECS`, wrapper prototypes.
- Integration/risk/study notes: timing constants are reused by mux/PES/TS code; this header is foundational but intentionally minimal.
