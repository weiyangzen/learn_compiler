# Research: sources/babeltrace/src/plugins/ctf/common/src/metadata/json/fcs-with-role.cpp

Source group: `group-000029-d9c461c905d9`
Grouped report: `Docs/researches/groups/group-000029-d9c461c905d9_research.md`

## `sources/babeltrace/src/plugins/ctf/common/src/metadata/json/fcs-with-role.cpp`
- Purpose: Implements a recursive IR visitor that finds field classes carrying specific unsigned-integer roles and/or the static-BLOB metadata-stream UUID role.
- Important symbols: Internal `Finder` visitor, `_tryAddUIntFc()`, recursive traversal over arrays/structs/optionals/variants, and exported `fcsWithRole()`.
- Dependencies: Depends on `ConstFcVisitor`, field-class aliases from `ctf-ir.hpp`, and `bt2c::contains`.
- Integration role: Used by metadata validation to locate role-bearing fields anywhere inside a scope tree, for checks like packet magic uniqueness and metadata-stream UUID legality.
- Risks: Results are returned as `std::unordered_set<const Fc *>`, so diagnostic selection order is nondeterministic. Traversal only recognizes roles on unsigned integer FCs and static-length BLOB FCs, matching current schema assumptions.
- Study notes: Composite nodes are not themselves collected; the finder only collects leaf FCs with relevant role semantics while still descending through containers.
