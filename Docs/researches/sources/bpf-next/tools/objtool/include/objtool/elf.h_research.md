# Research: sources/bpf-next/tools/objtool/include/objtool/elf.h

Source group: `group-004435-075b4c149a16`
Grouped report: `Docs/researches/groups/group-004435-075b4c149a16_research.md`

## `sources/bpf-next/tools/objtool/include/objtool/elf.h`
- Purpose: objtool’s in-memory ELF model plus creation/query/mutation helpers.
- Important symbols: `struct section`, `struct symbol`, `struct reloc`, `struct elf`; creation APIs for sections/symbols/relocs; lookup APIs; many inline classifiers and relocation accessors.
- Dependencies: `gelf.h`, kernel list/hash/rbtree/jhash helpers, `objtool/endianness.h`, `arch/elf.h`, checksum types.
- Integration role: foundational layer for objtool reads/writes, symbol correlation, relocation rewriting, ORC emission, livepatch post-processing.
- Risks/study notes: relocation helpers assume RELA-shaped access in several places; `mark_sec_changed()` mutates both section and owning ELF dirty bits; `_sym_next_reloc` packs a pointer plus jump-table tag bit, so pointer alignment assumptions matter.
