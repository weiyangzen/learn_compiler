# Research: sources/bpf-next/drivers/media/platform/chips-media/coda/coda-mpeg4.c

Source group: `group-002183-f4a711fc2304`
Grouped report: `Docs/researches/groups/group-002183-f4a711fc2304_research.md`

## `sources/bpf-next/drivers/media/platform/chips-media/coda/coda-mpeg4.c`
Purpose: MPEG-4 utility helpers for profile/level mapping and detection of initial visual object headers suitable for header repetition/padding logic.

Important symbols/configuration:
- `coda_mpeg4_profile()`, `coda_mpeg4_level()`.
- `coda_mpeg4_parse_headers()`: validates `VOS` + `VO` prefix and returns one of three small header lengths.

Dependencies:
- `coda.h`, V4L2 MPEG-4 enums, `memcmp`.

Integration role:
- Supports parsed profile/level reporting and initial-bitstream header duplication in BIT decode startup, similar to the MPEG-2 helper.

Risks:
- Detection only matches a small set of exact header layouts; streams with extra/variant headers will return 0 and skip the workaround.
- No deep MPEG-4 syntax parsing.

Study notes:
- Like `coda-mpeg2.c`, this file exists mainly to make first-buffer padding safer during decoder sequence initialization.
