# Research: sources/bpf-next/drivers/video/fbdev/c2p_planar.c

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/c2p_planar.c`
- Implements C2P conversion from 8-bit chunky pixels into classic planar framebuffers with separate planes, exporting `c2p_planar()`.
- Key pieces: `c2p_32x8()` transpose schedule, `perm_c2p_32x8[]`, `store_planar()` / `_masked()`, and the width-sliced main loop that handles leading, full, and trailing 32-pixel chunks. It depends on the same core transpose helpers and big-endian word stores.
- Risks/study notes: `bpp` is assumed to be 1..8 with no guard; exact-block single-word updates should be checked for the same mask-edge-case pattern as `c2p_iplan2()`; performance and correctness both rely on the documented big-endian assumption.
