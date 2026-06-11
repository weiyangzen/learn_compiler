# Research: sources/bpf-next/tools/objtool/elf.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/elf.c`
- Purpose: Objtool’s internal ELF manipulation library: open/read sections/symbols/relocs, symbol/section creation, relocation creation, instruction rewriting, and file writeback.
- Important symbols: `elf_open_read()`, `find_section_by_name()`, `find_symbol_by_*()`, `find_reloc_by_dest*()`, `elf_create_symbol()`, `elf_create_section_pair()`, `elf_init_reloc_*()`, `elf_write_insn()`, `elf_write()`.
- Dependencies: libelf/gelf, Linux interval-tree and hashing helpers, objtool relocation/symbol macros, and global `opts` for stats.
- Integration role: Shared substrate for everything else; both analysis and metadata emission depend on these lookup and mutation primitives.
- Risks: Complex ownership model around libelf `d_buf` is manually managed. Reloc growth rewrites pointer-linked structures and must update symbol reloc chains correctly. Some memory is intentionally leaked on close because the tool is short-lived.
- Study notes: Symbol handling includes demangling/trimming suffixes for lookup normalization and special parent/child linking for `.cold` subfunctions, which matters to CFG validation in `check.c`.
