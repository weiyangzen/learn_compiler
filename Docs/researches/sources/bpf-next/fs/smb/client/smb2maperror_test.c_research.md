# Research: sources/bpf-next/fs/smb/client/smb2maperror_test.c

Source group: `group-003664-737fbf377d75`
Grouped report: `Docs/researches/groups/group-003664-737fbf377d75_research.md`

## `sources/bpf-next/fs/smb/client/smb2maperror_test.c`
KUnit coverage for the SMB2 error-map binary search.

Important symbols and flow:
- `test_cmp_map()`: fetches a mapping through `smb2_get_err_map_test()` and compares status, errno, and status string against the canonical table entry.
- `maperror_test_check_search()`: iterates over the entire exported mapping table and validates every entry is found exactly.
- `maperror_suite`: registers the single KUnit suite `smb2_maperror`.

Dependencies:
- Test-only exports from `smb2maperror.c`, KUnit assertions, and shared `struct status_to_posix_error`.

Integration role:
- Confirms lookup integrity for all generated table entries, effectively testing the binary search contract and export plumbing.

Risks:
- It verifies successful lookup of known entries, but not sort-check failure behavior, unknown-status fallback, or logging/tracing side effects.
- If the generated table has duplicated statuses with different payloads, this test would not necessarily catch semantic ambiguity beyond exact table match.

Study notes:
- This is a narrow but valuable regression test because the production lookup path is table-driven and easy to break with generation changes.
