# Research: sources/bpf-next/drivers/video/fbdev/atafb.h

Source group: `group-003478-4cbebe414315`
Grouped report: `Docs/researches/groups/group-003478-4cbebe414315_research.md`

## `sources/bpf-next/drivers/video/fbdev/atafb.h`
- Purpose: shared prototype header for the Atari low-level drawing backends used by `atafb.c`.
- Key symbols: exported `copyarea`, `fillrect`, and `linefill` entry points for monochrome and interleaved 2/4/8-plane formats.
- Dependencies/integration: consumed by `atafb.c` and the per-format source files; all functions operate on `struct fb_info` plus `next_line`/geometry supplied by the caller.
- Risks/study notes: the API encodes layout knowledge implicitly; clipping/alignment guarantees come from callers, not this header.
