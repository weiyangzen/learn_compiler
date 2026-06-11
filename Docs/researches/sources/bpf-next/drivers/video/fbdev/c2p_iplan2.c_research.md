# Research: sources/bpf-next/drivers/video/fbdev/c2p_iplan2.c

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/c2p_iplan2.c`
- Implements C2P conversion from 8-bit chunky pixels into interleaved planar framebuffers with 2-byte interleave, exporting `c2p_iplan2()`.
- Important symbols: `c2p_16x8()` transpose pipeline, `perm_c2p_16x8[]`, `store_iplan2()` / `_masked()`, and the main line/block walker in `c2p_iplan2()`. It depends on `c2p_core.h`, unaligned big-endian helpers, and assumes `bpp` is 2/4/8.
- Risks/study notes: there is no runtime validation of `bpp`; storage is explicitly big-endian; the single-word path computes `last` from `((dst_idx + width) % 16)`, so exact 16-pixel coverage deserves scrutiny because the resulting mask can become zero.
