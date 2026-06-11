# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_fsverity.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_fsverity.c`
Sleepable LSM hook that retrieves and validates an fs-verity digest on file open. Key symbols are `bpf_dynptr_from_mem()`, `bpf_get_fsverity_digest()`, the fixed-size `digest`/`expected_digest` buffers, and flags `got_fsverity`/`digest_matches`. It integrates with fs-verity kfunc testing; study the bytewise compare loop and the assumption that the digest buffer layout matches `struct fsverity_digest` plus SHA-256 bytes.
