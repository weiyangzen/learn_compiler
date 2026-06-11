# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_tag.c

Source group: `group-004580-a8af681ccda6`
Grouped report: `Docs/researches/groups/group-004580-a8af681ccda6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/btf_tag.c`
Purpose: covers declaration tags and type tags in standalone, vmlinux-backed, and module-backed loading scenarios, especially rejection/acceptance behavior for `__user` and `__percpu` annotations.

Important symbols/configuration: `test_btf_decl_tag()` and `test_btf_type_tag()` are simple skeleton-load smoke tests gated by rodata `skip_tests`. `load_btfs()` centralizes vmlinux/module BTF loading and skip logic for missing type tags. The `*_mod_user`, `*_vmlinux_user`, `*_mod_percpu`, and `*_vmlinux_percpu` helpers selectively disable autoloaded programs and assert load success or failure.

Dependencies/integration: depends on several generated skeletons and on `bpf_testmod` module BTF. Uses `bpf_program__set_autoload()` to isolate specific verification paths.

Risks: strongly environment-dependent; skips are normal if kernel/module BTF lacks the relevant tag kinds. Most behavioral meaning is on the unseen BPF verifier side.

Study notes: the visible harness mainly encodes which combinations should fail verifier/load checks based on where the tagged types come from.
