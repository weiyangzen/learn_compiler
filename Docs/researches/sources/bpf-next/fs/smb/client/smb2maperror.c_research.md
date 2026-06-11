# Research: sources/bpf-next/fs/smb/client/smb2maperror.c

Source group: `group-003664-737fbf377d75`
Grouped report: `Docs/researches/groups/group-003664-737fbf377d75_research.md`

## `sources/bpf-next/fs/smb/client/smb2maperror.c`
Maps SMB2 NT status codes to Linux errnos using a generated sorted table and binary search, with tracing and optional logging.

Important symbols/configuration:
- `smb2_error_map_table[]`: populated by generated include `smb2_mapping_table.c`, expected to be sorted ascending by CPU-endian NT status.
- `cmp_smb2_status()` and `smb2_get_err_map()`: comparator plus `__inline_bsearch()` lookup.
- `map_smb2_to_linux_error()`: main entry point; returns success on zero status, suppresses noisy logging for `STATUS_MORE_PROCESSING_REQUIRED` and `STATUS_END_OF_FILE`, traces both success and error, and falls back to `-EIO` for unmapped codes.
- `smb2_init_maperror()`: init-time verifier that the generated table is sorted.
- KUnit export block under `CONFIG_SMB_KUNIT_TESTS`: exposes lookup/table metadata to tests without making them generally public.

Dependencies:
- SMB2 header definitions, NT status constants, tracing hooks, generated mapping data, and CIFS debug/error helpers.

Integration role:
- Central error-translation layer used after SMB2 replies are validated, ensuring protocol-specific statuses are normalized for Linux callers.

Risks:
- Correctness depends on the generated table remaining sorted and semantically aligned with kernel errno expectations.
- Unknown statuses collapse to `-EIO`, which is safe but loses detail and can hinder diagnosing new server behaviors.

Study notes:
- The generated include is part of the effective source here; table generation quality directly affects runtime semantics.
- The init-time sort check and KUnit hooks show this file is intentionally designed for verifiable lookup behavior.
