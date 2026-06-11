# Research: sources/bpf-next/include/video/vga.h

Source group: `group-003890-15e893433432`
Grouped report: `Docs/researches/groups/group-003890-15e893433432_research.md`

## `sources/bpf-next/include/video/vga.h`
Generic VGA access/header library: standard port numbers, register indices/bit masks, `struct vgastate`, save/restore prototypes, and a full set of inline MMIO/PIO access helpers for CRT/SEQ/GFX/ATTR registers with endian-aware fast-write support. It is foundational infrastructure used by multiple VGA/fb drivers; risks are implicit hardware side effects (especially attribute controller access sequencing), config-dependent I/O paths (`CONFIG_HAS_IOPORT`), and reliance on legacy VGA semantics.
