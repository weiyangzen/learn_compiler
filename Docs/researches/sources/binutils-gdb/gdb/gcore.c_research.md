# Research: sources/binutils-gdb/gdb/gcore.c

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/gcore.c`
- Purpose: main in-process corefile generation implementation behind the `generate-core-file` / `gcore` command.
- Important symbols/configuration: `create_gcore_bfd`, `write_gcore_file`, `gcore_command`, `gcore_memory_sections`, `gcore_find_signalled_thread`. Sparse-output tuning uses `SPARSE_BLOCK_SIZE` and `MAX_COPY_BYTES`. Memory-section discovery can come from `gdbarch_find_memory_regions`, target hooks, or `objfile_find_memory_regions`.
- Dependencies: BFD/ELF, target memory/register/core hooks, frame unwinding, inferior function calls (`call_function_by_hand` for `sbrk`), solib filtering, auxv page size, CLI command registration, and architecture memtag hooks.
- Integration role: creates the output BFD, asks arch/target code for note data, builds load/note sections, records program headers, copies memory and memory-tag contents, and exposes the CLI command. Fallback region discovery can synthesize stack and heap segments from frames/`sbrk`.
- Risks: sparse-writing logic assumes some later write will extend file size correctly; the note section currently satisfies that assumption. Heap derivation depends on calling inferior `sbrk` and a simple memory-layout model. `gcore_copy_callback` zero-fills unreadable pages inside readable mappings, which is pragmatic but may hide partial-read problems. Load-section elision relies on matching objfile sections and may miss edge cases.
- Study notes: key reading path is `gcore_memory_sections` -> `make_output_phdrs` -> `gcore_copy_callback`; key policy path is how region discovery falls back across arch/target/objfile sources.
