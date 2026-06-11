# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_sig_in_xattr.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_sig_in_xattr.c`
File-open LSM selftest that verifies an fs-verity-backed PKCS#7 signature stored in `user.sig` xattr. Important symbols are the `digest` buffer sized as `MAGIC + fsverity_digest + SHA256`, `sig`/`sig_size`, `user_keyring_serial`, `bpf_get_fsverity_digest()`, `bpf_get_file_xattr()`, and `bpf_verify_pkcs7_signature()`. It integrates file integrity and keyring helpers; study the comment explaining why the file uses a formatted digest buffer instead of a typed kernel struct.
