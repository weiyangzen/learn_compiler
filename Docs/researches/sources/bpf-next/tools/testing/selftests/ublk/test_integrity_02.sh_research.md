# Research: sources/bpf-next/tools/testing/selftests/ublk/test_integrity_02.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_integrity_02.sh`
Purpose: end-to-end integrity test for a loop device with separate data and metadata backing files, including expected failures when reftag, data, or apptag are corrupted. Important symbols: `fio` with `--md_per_io_size`, `--pi_chk`, `--pi_act 0`, corruption via `dd` into backing files, and expected error message regexes. Dependencies/integration: couples loop-target integrity support, fio’s PI features, and backing-file layout assumptions. Risks/study notes: message matching is exact-string based and therefore sensitive to fio/kernel wording changes.
