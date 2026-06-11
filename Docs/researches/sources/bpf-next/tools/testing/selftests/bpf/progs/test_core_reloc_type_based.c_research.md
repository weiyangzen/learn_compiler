# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_type_based.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_core_reloc_type_based.c`
Type-based CO-RE test for existence, matching, and size across named structs/unions/enums, anonymous typedefs, pointer typedefs, `restrict`, function-prototype typedefs, and arrays. Key symbols are the many local type declarations plus `core_reloc_type_based_output`, gated on `__builtin_preserve_type_info` and Clang 15+. It integrates as broad coverage of type-level CO-RE APIs; the risk is compiler-feature dependency, and the study point is how typedef normalization affects `exists`, `matches`, and `size` differently.
