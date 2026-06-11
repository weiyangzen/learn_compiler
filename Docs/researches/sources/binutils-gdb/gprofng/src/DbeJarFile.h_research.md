# Research: sources/binutils-gdb/gprofng/src/DbeJarFile.h

Source group: `group-000465-6a3aeb6ff32d`
Grouped report: `Docs/researches/groups/group-000465-6a3aeb6ff32d_research.md`

## `sources/binutils-gdb/gprofng/src/DbeJarFile.h`
Purpose: declaration of the JAR/ZIP reader wrapper.

Important symbols/configuration: public API is intentionally small: `get_entry()` and `copy()`. Private state is archive name, sorted filename table, and `Data_window`.

Dependencies: `Emsg.h`, forward declarations for `Data_window`, `ZipEntry`, and `Vector`.

Integration role: encapsulates archive parsing so higher layers only deal with lookup and extraction.

Risks: `struct EndCentDir` is referenced in a private method signature but not declared in this header; that relies on permissive declaration patterns from the implementation context and is easy to overlook during refactoring.

Study notes: the header understates complexity; most important behavior is in the parser/extractor implementation.
