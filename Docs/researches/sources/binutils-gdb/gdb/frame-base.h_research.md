# Research: sources/binutils-gdb/gdb/frame-base.h

Source group: `group-000307-e21aaf48127f`
Grouped report: `Docs/researches/groups/group-000307-e21aaf48127f_research.md`

## `sources/binutils-gdb/gdb/frame-base.h`
- Purpose: public contract for frame-base providers.
- Key symbols: callback typedefs `frame_this_{base,locals,args}_ftype`, `struct frame_base`, `frame_base_sniffer_ftype`, and registration APIs.
- Dependencies: frame objects, `CORE_ADDR`, `frame_unwind`.
- Integration role: lets debug-info-specific code define how to compute generic frame base, locals base, and args base, optionally sharing a low-level unwinder implementation.
- Risk/study note: comments make clear “base” is debug-format dependent and not the same concept as a frame ID’s stack address.
