# Research: sources/bpftrace/src/dwarf/dwunwind.cpp

Source group: `group-004692-cef65c9e07dc`
Grouped report: `Docs/researches/groups/group-004692-cef65c9e07dc_research.md`

## `sources/bpftrace/src/dwarf/dwunwind.cpp`
- Purpose: parses ELF/DWARF unwind info, canonicalizes DWARF expressions/rules, deduplicates entries, builds compact unwind tables, and generates per-process mapping records for eBPF-side stack unwinding.
- Important symbols/configuration: constants `CFT_ENTRY_SIZE`, `CHUNK_SIZE`; expression encoders `append_u*`, `expr_get*`, `convert_expression()`; `DWARFUnwind::add_expression()`, `add_object_file()`, `add_pid()`, `add_new_file()`, `read_eh_frame()`; process-map parser `read_process_maps()`.
- Dependencies/integration: depends on LLVM object/DWARF APIs, serialized format constants from `stdlib/stack/dwunwind_defs.h`, and `dwunwind_table.cpp` for compact offset-map generation. Output is fed through a callback into BPF maps by the loader.
- Risks: implementation is format- and LLVM-version-sensitive; many DWARF opcodes/location forms are rejected; chunk sizing and serialized sizes are rigid; file identity caching falls back from build-id to path/size/mtime; deleted or inaccessible mappings abort unwind setup.
- Study notes: the code reserves object ID `0`/entry ID `0` as sentinels; unwind table generation is incremental and chunked; current implementation only supports LLVM 21+ unwind-table extraction path, otherwise returns `UnsupportedFormat`.
