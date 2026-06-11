# Research: sources/bpf-next/tools/testing/selftests/ublk/test_common.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_common.sh`
Purpose: shared shell library for almost all ublk tests, providing environment setup, skip logic, backfile management, device add/delete/recover helpers, fio wrappers, and cleanup. Important symbols: `_prep_test`, `_create_ublk_dev`, `_add_ublk_dev`, `_recover_ublk_dev`, `_cleanup_test`, `run_io_and_remove`, `run_io_and_recover`, `UBLK_PROG`, and `UBLK_SKIP_CODE=4`. Dependencies/integration: assumes `kublk`, `metadata_size`, udev, fio, and root access depending on the path; this is the orchestration layer that turns the C server into kselftests. Risks/study notes: many helpers parse human-readable `kublk list` output with `grep|awk`, so output format changes can silently break the shell suite.
