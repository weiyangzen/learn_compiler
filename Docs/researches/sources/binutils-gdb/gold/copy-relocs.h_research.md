# Research: sources/binutils-gdb/gold/copy-relocs.h

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/copy-relocs.h`
- Purpose: declares the target-parameterized `Copy_relocs<sh_type, size, big_endian>` helper used by target code to manage `COPY` relocations safely.
- Important symbols:
  - Public API: `copy_reloc`, `any_saved_relocs`, `emit`, `emit_copy_reloc`.
  - Internal storage: `Copy_reloc_entry` records deferred relocation metadata, and `entries_` stores pending decisions.
  - State: `copy_reloc_type_` is target-specific; `dynbss_` and `dynrelro_` accumulate output storage for copied symbols.
- Dependencies: `elfcpp.h`, `reloc-types.h`, `output.h`, plus forward-declared gold symbol/layout/object types from included headers.
- Integration role: encapsulates generic `COPY`-reloc policy so target backends only need to supply relocation encoding details and call the helper during scan/emit phases.
- Risks:
  - The class retains raw pointers to symbols, objects, sections, and output data; lifetime assumptions are important.
  - `Addend` is typedef’d as `Elf_Addr`, while some method parameters use `Elf_Swxword`; readers should track signedness carefully.
- Study notes: this header contains the conceptual contract and deferred-relocation data model; the `.cc` file contains the policy implementation.
