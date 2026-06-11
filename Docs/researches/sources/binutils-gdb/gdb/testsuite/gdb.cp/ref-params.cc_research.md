# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/ref-params.cc

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ref-params.cc`
Purpose: broad reference-parameter fixture covering base/derived binding, multiple inheritance, const refs, non-const refs, overloads, and method dispatch. Important symbols are `Parent`/`Child`, `OtherParent`/`MultiChild`, `TestClass`, overloaded `const_ref_func`/`ref_func`, and numerous breakpoint markers in `main`. Integration role is validating GDB argument printing and overload matching for references; risk is optimization removing calls, mitigated by explicit dummy uses.
