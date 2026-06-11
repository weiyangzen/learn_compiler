# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/module_fentry_shadow.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/module_fentry_shadow.c`
- Purpose: regression test for resolving shadowed function names correctly between vmlinux BTF and module BTF when creating fentry trampolines.
- Important symbols/config: `get_bpf_testmod_btf_fd()` iterates BTF objects until it finds name `bpf_testmod`; the test looks up `bpf_fentry_shadow_test` in both vmlinux and module BTF, loads two identical tracing programs with distinct `attach_btf_id`/`attach_btf_obj_fd`, and ensures both links can coexist.
- Dependencies/integration: uses raw `bpf_prog_load()` with tiny instruction array, vmlinux BTF plus module BTF, and `bpf_link_create()`.
- Risks/study notes: narrow but important ABI test around symbol shadowing and trampoline address resolution.
