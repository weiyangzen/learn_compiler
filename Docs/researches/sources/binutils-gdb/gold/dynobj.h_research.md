# Research: sources/binutils-gdb/gold/dynobj.h

Source group: `group-000432-50e17de3a70a`
Grouped report: `Docs/researches/groups/group-000432-50e17de3a70a_research.md`

## `sources/binutils-gdb/gold/dynobj.h`
Purpose: declarations for dynamic-object parsing and versioning support used by gold.

Important symbols/configuration:
- `Dynobj` API: `soname()`, `needed()`, unknown-needed state, hash-table builders.
- `Sized_dynobj<size, big_endian>` declares ELF-section accessors and symbol-reading/layout hooks used by the linker core.
- Versioning classes: `Version_base`, `Verdef`, `Verneed_version`, `Verneed`, `Versions`.
- `Versions::Version_table` keys entries by canonicalized `(version, filename)` stringpool keys.

Dependencies:
- `stringpool.h`, `object.h`, STL containers.

Integration role:
- Defines the contract between generic linker code, DSO parsing, and ELF version-section emission.

Risks:
- Several methods intentionally `gold_unreachable()` on invalid call sites; callers must know dynobj-vs-relobj distinctions.
- `Verneed::add_name` comment suggests dedupe semantics, but dedupe actually happens one layer up in `Versions::add_need`.

Study notes:
- Useful as a roadmap before reading `dynobj.cc`; the class split is clean and matches the implementation.
