# Research: sources/bpf-next/tools/testing/selftests/ublk/test_shmemzc_02.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_shmemzc_02.sh`
Purpose: same hugetlbfs zero-copy path, but on a `loop` target backed by a real backfile. Important symbols: `_create_backfile`, `UBLK_BACKFILES[0]`, `_run_fio_verify_io --mem=mmaphuge:"$HTLB_FILE"`; device creation passes both `--htlb` file and loop backing file. Integration role: exercises data integrity, not just write submission, through the loop target. Risks/study notes: inherits the same hugepage and mount side effects as `_01`, and depends on helper semantics in `test_common.sh` for backfile lifecycle and fio verification policy.
