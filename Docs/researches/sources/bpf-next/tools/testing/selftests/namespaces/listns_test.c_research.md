# Research: sources/bpf-next/tools/testing/selftests/namespaces/listns_test.c

Source group: `group-004638-89576b7dc882`
Grouped report: `Docs/researches/groups/group-004638-89576b7dc882_research.md`

## `sources/bpf-next/tools/testing/selftests/namespaces/listns_test.c`
- Purpose: main functional smoke suite for the `listns()` syscall.
- Important symbols/config: covers unified listing, type filtering, pagination, `LISTNS_CURRENT_USER`, activity-only semantics, specific owner userns listing, multi-type filters, hierarchical visibility, and basic invalid-input handling through `struct ns_id_req`.
- Dependencies/integration: uses `wrappers.h` for the syscall wrapper, `../filesystems/utils.h` for helper setup, and manually packs `struct nsfs_file_handle` for limited reopen/type verification.
- Risks/study notes: some tests are mostly logging-oriented and only lightly constrain counts or exact outputs. Manual handle construction couples the suite to nsfs binary layout assumptions.
