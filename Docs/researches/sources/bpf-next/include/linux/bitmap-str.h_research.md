# Research: sources/bpf-next/include/linux/bitmap-str.h

Source group: `group-003744-8c3cf0fbc314`
Grouped report: `Docs/researches/groups/group-003744-8c3cf0fbc314_research.md`

## `sources/bpf-next/include/linux/bitmap-str.h`
- Purpose: string parsing/formatting API for kernel bitmaps.
- Important symbols: parse helpers from kernel and user buffers (`bitmap_parse*`, `bitmap_parselist*`), and formatting helpers for full bitmask or list output (`bitmap_print_to_pagebuf`, `bitmap_print_bitmask_to_buf`, `bitmap_print_list_to_buf`).
- Dependencies: only basic types plus `__user` annotations through included headers elsewhere.
- Integration role: used by procfs/sysfs/debugfs-style interfaces that expose or accept CPU masks, IRQ affinities, and similar bitmap-backed configuration.
- Risks: callers must provide correct `nbits`/`nmaskbits` and buffer windowing (`off`, `count`) semantics; user and kernel parsers are separate to preserve access rules.
- Study notes: thin declaration header, but important for text ABI surfaces because list format and raw bitmask format are both supported.
