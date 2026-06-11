# Research: sources/binutils-gdb/gprofng/src/Histable.h

Source group: `group-000469-ac631ae6c795`
Grouped report: `Docs/researches/groups/group-000469-ac631ae6c795_research.md`

## `sources/binutils-gdb/gprofng/src/Histable.h`
- Purpose: base type hierarchy for all histogrammable entities: code objects, data objects, I/O/heap pseudo-objects, and supporting view objects.
- Important pieces:
  - `Histable::Type` includes code/data plus `IOACTFILE`, `IOACTVFD`, `IOCALLSTACK`, `HEAPCALLSTACK`.
  - `NameFormat` controls function/instruction/line naming.
  - Base comparison support via `comparable_objs`, `id`, `get_compare_obj()`, `convertto()`.
- Declares derived lightweight types:
  - `Other`: generic placeholder histable
  - `DbeInstr`: instruction object with function-relative address and inline/source mapping helpers
  - `DbeEA`: effective address wrapper around `DataObject`
  - `DbeLine`: source-line object supporting base/per-function variants
  - `HistableFile`: histable carrying `DbeFile`
- Dependencies: `Expression`, `dbe_structs.h`, messaging, and forward declarations for source/function/data types.
- Integration role: central polymorphic contract used across sorting, conversion between tabs/views, and cross-experiment comparison.
- Risks/study notes: comments document nuanced `DbeLine` subtype semantics that are easy to break if callers assume one-to-one line/function mapping.
