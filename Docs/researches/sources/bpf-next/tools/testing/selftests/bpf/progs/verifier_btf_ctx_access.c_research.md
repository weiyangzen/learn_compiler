# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_btf_ctx_access.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_btf_ctx_access.c`
- Purpose: validates BTF-typed context access rules for fentry programs.
- Important symbols/config: `btf_ctx_access_accept`, `ctx_access_u32_pointer_accept`, three narrow-load rejectors, and `ctx_access_const_void_pointer_accept`; rejection messages assert that pointer arguments in BTF ctx must be loaded as 8-byte slots.
- Dependencies/integration: depends on BTF-enabled attach points like `fentry/bpf_modify_return_test` and `fentry/bpf_fentry_test9/10`.
- Risks/study notes: narrow loads from BTF ctx argument slots are the core negative case. This file is a small, focused reference for “ctx slot contains pointer value, not pointee.”
