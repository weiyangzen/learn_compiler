# Research: sources/binutils-gdb/gold/copy-relocs.cc

Source group: `group-000431-4553018970ce`
Grouped report: `Docs/researches/groups/group-000431-4553018970ce_research.md`

## `sources/binutils-gdb/gold/copy-relocs.cc`
- Purpose: implements `Copy_relocs` template methods for deciding, deferring, and emitting ELF `COPY` relocations.
- Important symbols:
  - `copy_reloc(...)`: main entry during relocation scanning; either emits/creates copy-reloc state or saves the relocation for later.
  - `need_copy_reloc(...)`: requires `--copyreloc`, nonzero symbol size, and a non-writable input section.
  - `make_copy_reloc(...)`: allocates storage in `.bss` or `.data.rel.ro`, marks the defining dynobj as needed, and emits the dynamic `COPY` reloc.
  - `emit_copy_reloc(...)`: calls `symtab->define_with_copy_reloc(...)` then `reloc_section->add_global_generic(...)`.
  - `emit(...)`: flushes deferred relocations only for symbols still coming from a dynobj.
- Dependencies: `gold.h`, `symtab.h`, `copy-relocs.h`, plus `Layout`, `Output_data_space`, `Output_data_reloc`, `Sized_symbol`, `Sized_relobj_file`, `Task_lock_obj`, and global `parameters`.
- Integration role: sits in the target relocation scan path. It bridges symbol resolution, output section layout, and dynamic relocation emission.
- Risks:
  - Alignment logic is heuristic: it derives alignment from defining section and symbol value, because ELF does not encode symbol alignment directly.
  - Protected dynamic symbols trigger an error path; callers must expect diagnostics instead of relocation generation.
  - Deferred relocations depend on later symbol state changes (`is_from_dynobj()`), so ordering of symbol resolution versus emit matters.
  - `.data.rel.ro` handling is tied to `-z relro`; readonly copy-reloc placement changes with configuration.
- Study notes: the emitted section choice (`.bss` vs `.data.rel.ro`) and the “save then maybe emit later” design are the key behaviors to remember.
