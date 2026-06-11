# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_common.c

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_common.c`
- Purpose: bounds-checked wrappers around `memcpy`/`memset` for TS/PSI buffer generation.
- Key symbols: `vidtv_memcpy()`, `vidtv_memset()`, `pr_err_ratelimited` overflow reporting.
- Integration/risk/study notes: many writer functions rely on these wrappers instead of raw memory ops to avoid silently overrunning mux buffers; on overflow they write nothing and return `0`, so callers must propagate short writes correctly.
