# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-rtti.cc

Source group: `group-000389-c08a516954ed`
Grouped report: `Docs/researches/groups/group-000389-c08a516954ed_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-var-rtti.cc`
Purpose-built C++ MI varobj test for RTTI-sensitive type rendering and updates. Key symbols are polymorphic `Base`/`Derived`, `First`/`MultipleDerived`, and the `use_rtti_*`, `type_update_when_use_rtti_test`, and `skip_type_update_when_not_use_rtti_test` functions whose `/*: ... :*/` blocks embed the actual MI/DejaGNU expectations (`set print object`, varobj creation, child listing, type-change checks). It depends on C++ RTTI, vtable emission via `virtual ~Base()`, and the testsuite harness that parses the inline directives. Main risk/study point is debugger handling of dynamic type vs static type across pointers, refs, nested fields, multiple inheritance layout, and null-to-derived transitions.
