# Research: sources/bpftrace/src/format_string.h

Source group: `group-004693-7f4c58ec77f1`
Grouped report: `Docs/researches/groups/group-004693-7f4c58ec77f1_research.md`

## `sources/bpftrace/src/format_string.h`
- Purpose: declares parsed-format data model (`FormatSpec`, `FormatString`) and `FormatError`.
- Important symbols: public `fragments` and `specs` allow external manual validation; `serialize()` reparses on deserialization if caches are empty.
- Dependencies: `<regex>`, `<tuple>`, `types.h`, cereal friendship.
- Integration role: lightweight reusable formatting object that can be stored, serialized, and reused after AST/codegen phases.
- Risks: `FormatError` exposes only logging, not an accessor for the message; callers rely on `ErrorInfo` rendering.
- Study notes: API separates static validation (`check`) from runtime value formatting (`format`), which matters because some runtime `Primitive` variants cannot be fully type-checked statically.
