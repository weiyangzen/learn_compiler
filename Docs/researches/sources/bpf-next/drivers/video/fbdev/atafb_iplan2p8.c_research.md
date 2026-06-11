# Research: sources/bpf-next/drivers/video/fbdev/atafb_iplan2p8.c

Source group: `group-003478-4cbebe414315`
Grouped report: `Docs/researches/groups/group-003478-4cbebe414315_research.md`

## `sources/bpf-next/drivers/video/fbdev/atafb_iplan2p8.c`
- Purpose: low-level ops for 8-plane interleaved Atari layouts (`BPL=8`), used for deeper pseudocolor modes.
- Key symbols: `copyarea()` extends the parity-aware shuffling pattern to four 32-bit words per chunk; `fillrect()`/`linefill()` expand colors into four masks.
- Dependencies/integration: same helper stack as other `iplan2p*` files, selected by `atafb.c` when `bits_per_pixel` is 8.
- Risks/study notes: widest data path and most duplicated state; correctness depends on exact plane ordering and the helper masks matching Atari memory layout.
