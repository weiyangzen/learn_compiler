# Research: sources/binutils-gdb/gprofng/src/DbeFile.h

Source group: `group-000465-6a3aeb6ff32d`
Grouped report: `Docs/researches/groups/group-000465-6a3aeb6ff32d_research.md`

## `sources/binutils-gdb/gprofng/src/DbeFile.h`
Purpose: declaration of `DbeFile`, the file-resolution/state holder.

Important symbols/configuration: bitmask flags distinguish fiction/load object/source/java/class/jar/directory/file states. Public API includes resolution, stat comparison, archive extraction helpers, and exposed state like `inArchive`, `filetype`, `container`, `orig_location`, `experiment`.

Dependencies: forward declarations for `DbeJarFile`, `Experiment`, `Vector`; relies on `dbe_stat_t` from included project headers via transitive includes.

Integration role: typed wrapper around a logical filename plus all runtime resolution metadata.

Risks: substantial mutable state is public, so invariants rely on convention. Flag combinations are meaningful and easy to misuse.

Study notes: use header plus `get_location()` implementation together; the enum flags define most control flow.
