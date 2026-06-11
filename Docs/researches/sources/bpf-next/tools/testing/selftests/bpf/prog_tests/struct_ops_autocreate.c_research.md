# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/struct_ops_autocreate.c

Source group: `group-004586-174f04963e91`
Grouped report: `Docs/researches/groups/group-004586-174f04963e91_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/struct_ops_autocreate.c`
- Purpose: tests libbpf struct-ops autocreation, optional maps, partial loads, and autoload selection driven by struct-ops map contents/shadow vars.
- Important symbols: `cant_load_full_object()` captures libbpf logs and expects `-ENOTSUP` when a mismatched struct-ops map is autocreated; `can_load_partial_object()` disables autocreate on one map and checks autoload changes; `autoload_and_shadow_vars()` swaps a struct-op function pointer before load.
- Dependencies: `struct_ops_autocreate.skel.h`, `struct_ops_autocreate2.skel.h`, libbpf log capture helpers, and `bpf_testmod` struct_ops attach behavior.
- Integration role: userspace-only validation of libbpf’s pre-load object rewriting/autoload rules for struct_ops maps.
- Risks/study notes: assertions are mostly about libbpf-side state transitions rather than kernel runtime; `check_test_1_link()` ignores its `map` parameter.
