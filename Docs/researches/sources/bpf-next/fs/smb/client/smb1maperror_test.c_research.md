# Research: sources/bpf-next/fs/smb/client/smb1maperror_test.c

Source group: `group-003663-4396ef364865`
Grouped report: `Docs/researches/groups/group-003663-4396ef364865_research.md`

## `sources/bpf-next/fs/smb/client/smb1maperror_test.c`
- Purpose: KUnit coverage for the SMB1 error-table search helpers and exported generated tables.
- Important symbols: `DEFINE_CHECK_SEARCH_FUNC`, `test_cmp_ntstatus_to_dos_err`, `test_cmp_smb_to_posix_error`, `maperror_suite`.
- Dependencies: KUnit, test-only exports declared in `smb1proto.h` and provided by `smb1maperror.c`.
- Integration role: verifies that binary-search helpers return exact table entries for every exported element.
- Risks: tests validate lookup consistency, not semantic correctness of the mappings themselves.
- Study notes: these are structural table tests, not transport-level packet tests.
