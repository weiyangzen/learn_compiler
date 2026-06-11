# Research: sources/bpf-next/tools/testing/selftests/ublk/test_shmemzc_04.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_shmemzc_04.sh`
Purpose: tests read-only shared-buffer registration on a `null` target. Important flags: `_add_ublk_dev ... --rdonly_shmem_buf` and fio `--rw=randwrite`; the comment explains the server only reads from the shared buffer, so write I/O still works without `FOLL_WRITE`. Integration role: validates the ABI/behavior around `UBLK_BUF_F_READ` style buffer pinning. Risks/study notes: semantics are subtle because “read-only buffer” describes server page pinning, not user-visible device write prohibition.
