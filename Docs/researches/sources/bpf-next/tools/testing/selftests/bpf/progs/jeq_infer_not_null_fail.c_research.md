# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/jeq_infer_not_null_fail.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/jeq_infer_not_null_fail.c`
Purpose: regression for unsound NULL inference across `!=` comparison of unrelated pointer classes. It compares a `map_value_or_null` lookup result to a `PTR_TO_BTF_ID` field (`inner_map_meta`) in inline asm and then dereferences the map value register directly. Study note: equality/inequality against another pointer must not promote `map_value_or_null` to non-NULL unless the verifier can prove aliasing semantics.
