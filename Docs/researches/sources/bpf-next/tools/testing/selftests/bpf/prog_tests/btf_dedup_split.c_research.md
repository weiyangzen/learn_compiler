# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_dedup_split.c

Source group: `group-004579-331edeed8684`
Grouped report: `Docs/researches/groups/group-004579-331edeed8684_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_dedup_split.c`
Purpose: focused selftest suite for split BTF deduplication, especially when a split BTF overlays a base/main BTF and contains duplicates, forward declarations, or module/kernel type references.

Important symbols/configuration:
- `test_split_simple()`: builds a base BTF with `int`, pointer, struct, typedef; creates a split BTF on top; intentionally duplicates `int`, `struct s1`, and `typedef t1`; verifies pre-dedup and post-dedup raw layouts and C dumps.
- `test_split_fwd_resolve()`: checks that split-BTF forward declarations (`s2`, `s3`) resolve against matching base-BTF concrete structs during dedup.
- `test_split_struct_duped()`: tests a more complex split graph where duplicated `struct s1` coexists with a new concrete `struct s2` and with pointers both to the concrete struct and to a forward declaration.
- `btf_add_dup_struct_in_cu()` and `test_split_dup_struct_in_cu()`: verify that duplicate anonymous structs within one CU dedup correctly, and that repeating the same CU on top of an already deduped base still converges to the same canonical graph.
- `mod_funcs[]` and `test_split_module()`: runtime validation against real kernel/module BTF. It parses `/sys/kernel/btf/bpf_testmod` as split BTF over vmlinux BTF and ensures function parameter terminal types resolve into base BTF IDs, not duplicate split-BTF copies.
- `test_btf_dedup_split()`: subtest dispatcher.

Dependencies:
- libbpf BTF construction/manipulation APIs: `btf__new_empty`, `btf__new_empty_split`, `btf__set_pointer_size`, `btf__add_*`, `btf__dedup`, `btf__parse_split`, `btf__load_vmlinux_btf`, `btf__find_by_name_kind`, `btf__type_by_id`.
- Selftest helpers from `test_progs.h` and `btf_helpers.h`, especially `ASSERT_*`, `VALIDATE_RAW_BTF`, and `btf_type_c_dump()`.

Integration role:
- Complements `btf.c` by targeting split-BTF-specific behavior rather than generic BTF validation.
- Protects a critical integration point for kernel/module BTF, CO-RE-style type sharing, and dedup between base and split type graphs.

Risks:
- `test_split_module()` depends on live system artifacts: vmlinux BTF and `/sys/kernel/btf/bpf_testmod`. Missing module/BTF support causes environment-sensitive outcomes.
- Several tests assume 64-bit pointer size via `btf__set_pointer_size(..., 8)`; behavior is intentionally normalized to avoid host-arch variation.
- Raw-type expectations are exact; any libbpf canonicalization or C-dump naming changes can require synchronized updates.

Study notes:
- The central concept is that split BTF starts with visible access to base types, but can still append duplicates that must later collapse back onto canonical base IDs.
- The module test illustrates the most important invariant: reference chains in split BTF may include split-local modifiers/pointers, but the resolved underlying kernel object types should remain base-BTF types.
- Compared with `btf.c`, this file is smaller and more architectural: it tests graph resolution across two BTF namespaces rather than broad per-kind validation.
