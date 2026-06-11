# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/kptr_xchg_inline.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/kptr_xchg_inline.c`
Purpose: tests `bpf_kptr_xchg` and `bpf_obj_drop` when referenced only from inline asm. The hidden BSS `__kptr` `ptr` is exchanged with `NULL`, dropped if non-NULL, and `__btf_root()` exists solely to force BTF FUNC records for kfuncs otherwise only seen in asm. Study note: this file is mostly about toolchain/linker metadata generation.
