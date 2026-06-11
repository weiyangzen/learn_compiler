# Research: sources/binutils-gdb/gdb/minidebug.c

Source group: `group-000330-12dbb28d654a`
Grouped report: `Docs/researches/groups/group-000330-12dbb28d654a_research.md`

## `sources/binutils-gdb/gdb/minidebug.c`
- Purpose: support for loading compressed `.gnu_debugdata` MiniDebugInfo from an object file and exposing it as a lazily-decompressed BFD.
- Important symbols/config: `gnu_debug_key` caches the decompressed BFD per enclosing BFD; under `HAVE_LIBLZMA`, `gdb_lzma_stream`, `lzma_open`, and `gdb_lzma_stream::read/stat` implement blockwise decompression from the section.
- Dependencies: BFD/iovec abstractions, objfile/symfile layers, optional `liblzma`, and a registry attached to `bfd`.
- Integration role: enables separate debug info embedded inside binaries to participate in normal symbol loading via `find_separate_debug_file_in_section`.
- Risks: feature is compile-time optional; without LZMA support it only warns. The stream keeps one decompressed block cached, so correctness depends on `lzma_index` metadata and repeated block lookup.
- Study notes: the interesting path is `find_separate_debug_file_in_section` -> `gdb_bfd_openr_iovec` -> `gdb_lzma_stream::read`; this is a clean example of on-demand decompression plumbing.
