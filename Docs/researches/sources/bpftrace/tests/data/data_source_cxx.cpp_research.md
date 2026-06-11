# Research: sources/bpftrace/tests/data/data_source_cxx.cpp

Source group: `group-004699-dce87e5b12ae`
Grouped report: `Docs/researches/groups/group-004699-dce87e5b12ae_research.md`

## `sources/bpftrace/tests/data/data_source_cxx.cpp`
- Purpose: C++ fixture for inheritance/layout/debug-info tests that cannot use BTF.
- Key symbols: class hierarchy `Parent`/`Child`/`GrandChild`, diamond-ish `Top`/`Left`/`Right`/`Bottom`, mixed-base `Multi`, and functions `func_1/2/3` using `dynamic_cast` and references.
- Integration/risk/study notes: designed to expose base-class fields, shadowing, multiple inheritance, and reference members in DWARF/field analysis. Layout/debug info can vary more across compilers than the C fixture.
