# Research: sources/binutils-gdb/gdb/c-varobj.c

Source group: `group-000287-dd15df941983`
Grouped report: `Docs/researches/groups/group-000287-dd15df941983_research.md`

## `sources/binutils-gdb/gdb/c-varobj.c`
- Purpose: implements MI/varobj child enumeration and naming logic for C and C++ values.
- Important symbols:
  - `adjust_value_for_child_access`: canonicalizes parent access by dereferencing pointers-to-struct/union and optionally casting to actual RTTI type.
  - `c_number_of_children`, `c_describe_child`, `c_value_of_variable`: C varobj child counting, naming, path-expression generation, and display string generation.
  - `varobj_is_anonymous_child`: recognizes synthetic names for anonymous struct/union children.
  - `cplus_number_of_children`, `cplus_describe_child`, `cplus_class_num_children`: C++ extensions adding fake `public`/`private`/`protected` sections and base-class handling.
  - exported ops tables: `c_varobj_ops`, `cplus_varobj_ops`.
- Dependencies: ties together `value`, `type`, RTTI/objectprint settings, `varobj` APIs, and value printing.
- Integration role: determines how frontends see expandable variables, including field trees and expression paths for updating/evaluating children.
- Risks:
  - Path expression generation is heuristic and can intentionally return empty strings for anonymous/unaddressable children.
  - Pointer dereference failures are swallowed into null child values rather than surfaced as exceptions.
  - C++ “fake child” grouping by accessibility depends on field ordering and omits artificial/vptr fields manually.
- Study notes: child metadata is computed in one place (`c_describe_child` / `cplus_describe_child`), then thin wrappers expose name/type/value/path individually.
