# Research: sources/bpf-next/include/linux/ascii85.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/ascii85.h`
- Purpose: tiny inline ASCII85 encoder helpers.
- Important symbols: `ASCII85_BUFSZ`, `ascii85_encode_len()` returning `DIV_ROUND_UP(len, 4)`, `ascii85_encode()` converting one `u32` chunk to either `"z"` or 5 printable chars plus NUL.
- Dependencies/integration: depends on `linux/math.h` and basic types; likely used in debugging or compact textual encodings.
- Risks/study notes: `ascii85_encode_len()` counts encoded 32-bit groups, not final character bytes; callers must still budget for 1-char `"z"` compression vs 5-char expansion and terminators.
