# Research: sources/binutils-gdb/gdb/frame-base.c

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/frame-base.c`
- Purpose: registry and dispatch for high-level frame-base providers used to compute frame, locals, and args base addresses.
- Key symbols: `default_frame_base`, per-`gdbarch` `frame_base_table`, `frame_base_append_sniffer`, `frame_base_set_default`, `frame_base_find_by_frame`.
- Dependencies: `frame.h`, `gdbarch` registry storage, `GDBARCH_OBSTACK_ZALLOC`.
- Integration role: architecture/debug-info specific code can register sniffers that choose the appropriate `frame_base` implementation for a frame.
- Risks: default implementation just calls `get_frame_base`, explicitly described as legacy/sigh-worthy; if no better provider is installed, locals/args addressing may be only approximate.
- Study note: low-level unwinder choice and high-level base choice are separate systems; this file governs only the latter.
