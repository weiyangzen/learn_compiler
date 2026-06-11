# Research: sources/bpf-next/drivers/video/fbdev/atafb_utils.h

Source group: `group-003478-4cbebe414315`
Grouped report: `Docs/researches/groups/group-003478-4cbebe414315_research.md`

## `sources/bpf-next/drivers/video/fbdev/atafb_utils.h`
- Purpose: performance-oriented inline utility layer for Atari fbdev blits, combining 68k assembly memory ops with bitplane mask expansion helpers.
- Key symbols: `fb_memclear*`, `fb_memset255`, `fb_memmove`, `fast_memmove`; under `#ifdef BPL`, lookup tables plus `expand*`, `fill*`, and `memmove32_col()` generate per-plane helpers.
- Dependencies/integration: included directly into per-format C files with `BPL` set to 2/4/8; assumes 68k-friendly codegen and Atari bitplane ordering.
- Risks/study notes: architecture-specific inline asm, comments explicitly mention 68020+ unaligned access assumptions, return values mimic old helpers rather than libc semantics, and compile-time `BPL` changes behavior substantially.
