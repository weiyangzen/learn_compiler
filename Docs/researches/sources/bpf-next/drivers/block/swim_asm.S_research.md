# Research: sources/bpf-next/drivers/block/swim_asm.S

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/swim_asm.S`
Purpose: 68k assembly helpers for SWIM floppy sector-header and sector-data reads where precise timing is required.

Important symbols/configuration:
- Exported entry points: `swim_read_sector_header`, `swim_read_sector_data`.
- Internal helpers: `mfm_read_addrmark`, `mfm_read_data`.
- Constants define register offsets, structure field offsets, retry/time values, and fixed `sector_size = 512`.
- Embedded address/data mark byte patterns for MFM decoding.

Dependencies:
- Called from `swim.c`.
- Assumes exact memory-mapped register layout from the C `struct swim`.

Integration role:
- Low-level decoder used during sector scanning/reads; the C driver handles higher-level seek/head/media logic.

Risks:
- Hard-coded timing/retry constants and register offsets make this extremely hardware- and ABI-sensitive.
- Returns `-1` on many timeout/error conditions; callers must interpret partial/no data carefully.
- Fixed 512-byte sector assumption is baked into the data path.

Study notes:
- Both routines temporarily program SWIM mode registers before waiting for address/data marks.
- `mfm_read_data` returns the number of bytes read, not just success/failure, and consumes CRC bytes after payload.
