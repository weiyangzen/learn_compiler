# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/coda-mpeg2.c

Source group: `group-002183-f4a711fc2304`
Grouped report: `Docs/researches/groups/group-002183-f4a711fc2304_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-mpeg2.c`
Purpose: MPEG-2 utility helpers for mapping parsed profile/level IDs to V4L2 enums and detecting a sequence+extension header prefix in an input buffer.

Important symbols/configuration:
- `coda_mpeg2_profile()`, `coda_mpeg2_level()`.
- `coda_mpeg2_parse_headers()`: recognizes 22-byte or 86-byte header layouts, with optional following start-code prefix.

Dependencies:
- `coda.h`, V4L2 MPEG-2 enum definitions, basic `memcmp`.

Integration role:
- Used by control/profile reporting and by BIT decoder bitstream prefill logic when the first buffer is too small and headers may need to be repeated for sequence init.

Risks:
- Header detection is heuristic and only checks specific leading layouts; valid but differently arranged MPEG-2 headers will not be recognized.
- No full parsing of quant matrices/extensions beyond fixed offsets.

Study notes:
- This is a narrow “can we safely duplicate the leading headers?” helper, not a general MPEG-2 parser.
