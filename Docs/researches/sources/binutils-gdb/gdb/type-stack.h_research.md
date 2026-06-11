# Research: sources/binutils-gdb/gdb/type-stack.h

Source group: `group-000397-fe418bd402a1`
Grouped report: `Docs/researches/groups/group-000397-fe418bd402a1_research.md`

## `sources/binutils-gdb/gdb/type-stack.h`
Declares the `type_stack` container used by parsers to build nested type expressions. Important symbols are `enum type_pieces`, `union type_stack_elt`, push/pop helpers for payload-bearing entries, `insert` overloads, `append`, `follow_type_instance_flags`, and `follow_types`; integration depends on disciplined LIFO/payload usage, and the main study point is how the API prevents partially-popped invalid states by leaving payload-bearing tags on the stack until a matching `pop_*` call.
