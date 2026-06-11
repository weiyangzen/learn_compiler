# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_list.c

Source group: `group-004583-bba6b4df3746`
Grouped report: `Docs/researches/groups/group-004583-bba6b4df3746_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/linked_list.c`
- Purpose: host-side selftest for BPF linked-list support, covering verifier rejection paths, successful push/pop/list-in-list execution, and kernel BTF validation rules around `bpf_list_head`/`bpf_list_node`.
- Important symbols/config: `linked_list_fail_tests[]` enumerates expected verifier errors by program name; `test_linked_list_fail_prog()` opens `linked_list_fail` with a large `kernel_log_buf` and asserts substring matches; `test_linked_list_success()` runs multiple skeleton programs by mode (`PUSH_POP`, `PUSH_POP_MULT`, `LIST_IN_LIST`, `TEST_ALL`) and optionally clears backing maps with `clear_fields()`.
- Dependencies/integration: uses libbpf skeletons `linked_list*.skel.h`, `bpf_prog_test_run_opts()` with `pkt_v4`, and direct BTF construction APIs (`btf__add_struct`, `btf__add_field`, `btf__add_decl_tag`, `btf__load_into_kernel`) to validate kernel-side type rules.
- Risks/study notes: many assertions depend on exact verifier log text and exact BTF type IDs/offsets, so this file is brittle to verifier/BTF diagnostic wording changes; the BTF subtests are especially valuable for understanding ownership-cycle, missing-lock, and `contains:` decl-tag semantics.
