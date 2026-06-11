# Research: sources/bpf-next/drivers/firmware/efi/libstub/bitmap.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/bitmap.c`
- Purpose: local bitmap set/clear primitives for the stub build.
- Important symbols: `__bitmap_set()`, `__bitmap_clear()`.
- Dependencies: only `<linux/bitmap.h>` macros/types.
- Integration role: provides small standalone bitmap helpers because the stub cannot freely reuse all kernel runtime pieces.
- Risks/study notes: straightforward word-at-a-time logic; worth noting no SPDX header is present in the visible snippet.
