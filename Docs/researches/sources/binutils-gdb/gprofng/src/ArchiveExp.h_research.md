# Research: sources/binutils-gdb/gprofng/src/ArchiveExp.h

Source group: `group-000463-135b0c11daa7`
Grouped report: `Docs/researches/groups/group-000463-135b0c11daa7_research.md`

## `sources/binutils-gdb/gprofng/src/ArchiveExp.h`
- Purpose: declares `ArchiveExp`, a thin `Experiment` subclass for archived experiment handling.
- Important symbols/config:
  - Public methods: constructor, destructor, `createLinkToFndrArchive()`, `read_data()`.
  - Private flags: `force_flag`, `copyso_flag`, `use_fndr_archives`.
- Dependencies/integration:
  - Includes `Experiment.h`; forward-declares `LoadObject`.
- Integration role: interface boundary for archive-specific experiment operations.
- Risks:
  - Flag semantics are opaque here; behavior is defined almost entirely in implementation and inherited base class code.
- Study notes: most real behavior is in `ArchiveExp.cc`; header mainly documents that archive handling is a specialization, not a separate subsystem.
