# Research: sources/binutils-gdb/gdb/elfread.c

Source group: `group-000300-6fc1465fc754`
Grouped report: `Docs/researches/groups/group-000300-6fc1465fc754_research.md`

## `sources/binutils-gdb/gdb/elfread.c`
- Purpose: main ELF symbol-file reader for GDB, handling segment metadata, minimal symbols, DWARF/CTF selection, probe discovery, and GNU ifunc resolution support.
- Important symbols: `elf_symfile_segments` derives load segments and section-to-segment mapping; `elf_symtab_read` classifies ELF symbols into GDB minimal symbol kinds; `elf_rel_plt_read` synthesizes `@got.plt` slot symbols for ifunc support; `elf_symfile_read_dwarf2` manages DWARF init and separate-debug fallback; `elf_symfile_read` orchestrates the whole read path.
- Important configuration: `always_read_ctf` controls whether CTF is loaded even when DWARF exists; `debug_gnu_ifunc` enables verbose ifunc tracing; both are installed as set/show commands in `INIT_GDB_FILE`.
- GNU ifunc integration: caches resolved targets per objfile (`elf_gnu_ifunc_cache`), resolves by cache or GOT slot, can fall back to calling the resolver, and manages helper breakpoints (`bp_gnu_ifunc_resolver` / `_return`) to learn resolved targets dynamically.
- Dependencies: heavy BFD/ELF internals usage, minimal symbol reader, DWARF public init, CTF reader, breakpoint/inferior/call machinery, auxv, and probe backends. This file is a central bridge between object-file format details and GDB symbol/runtime subsystems.
- Risks: symbol classification is full of ABI quirks: PLT detection, synthetic symbols, MIPS special section indices, ifunc resolution via live inferior state, separate-debug interactions, and malformed ELF tolerance. Bugs here can silently skew symbol lookup or call targets.
- Study notes: read this in layers: section discovery, minimal-symbol ingestion, synthetic/GOT helpers, DWARF/CTF decision logic, then ifunc runtime support. The ifunc machinery is especially cross-cutting.
