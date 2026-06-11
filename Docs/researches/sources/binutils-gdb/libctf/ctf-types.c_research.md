# Research: sources/binutils-gdb/libctf/ctf-types.c

Source group: `group-000515-e2b752d769d0`
Grouped report: `Docs/researches/groups/group-000515-e2b752d769d0_research.md`

## `sources/binutils-gdb/libctf/ctf-types.c`
- Main type-query implementation for libctf: member/enum/type/variable iteration, type resolution, type naming, size/alignment, compatibility, array/function/member queries, and recursive type visiting.
- Important symbols include `ctf_member_next()`, `ctf_enum_next()`, `ctf_type_next()`, `ctf_variable_next()`, `ctf_type_resolve*()`, `ctf_type_aname()`, `ctf_type_size()`, `ctf_type_align()`, `ctf_type_compat()`, `ctf_member_info()`, `ctf_func_type_info()`. Depends on dynamic-type accessors, string lookup, and parent/child dict semantics. Risks/study: many paths must propagate errors back to the original dict, unnamed-member recursion is subtle, and slices/forwards/nonrepresentable types are handled as special cases throughout.
