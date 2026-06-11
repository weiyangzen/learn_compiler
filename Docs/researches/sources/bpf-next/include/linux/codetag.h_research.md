# Research: sources/bpf-next/include/linux/codetag.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/codetag.h`
- Purpose: generic code-tagging framework for creating and iterating tagged callsites stored in dedicated ELF sections.
- Important symbols/configuration: `struct codetag` records module name, function, filename, line, and flags; `struct codetag_type_desc` describes a tag section and module load/unload hooks; `CODE_TAG_INIT` populates metadata at compile time; iterator and module-section helpers support runtime discovery and module integration.
- Dependencies: types plus optional module support; section naming is based on `__start_`/`__stop_` ELF linker symbols.
- Integration role: subsystems can define a codetag type, emit tagged records into custom ELF sections, then iterate/report them at runtime, including across modules.
- Risks: section-memory management for modules is conditional and customizable; incorrect `tag_size` or section handling would corrupt iteration. This is tightly coupled to linker/module loader behavior.
- Study notes: useful to view as metadata instrumentation infrastructure rather than tracing proper. `CODETAG_FLAG_INACCURATE` hints some tags may be approximate.
