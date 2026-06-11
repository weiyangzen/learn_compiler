# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stripe_01.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stripe_01.sh`
Purpose: basic stripe-target write-and-verify test over two 256 MiB backfiles. Important symbols: `_add_ublk_dev -t stripe ...` and `_run_fio_verify_io --size=512M`. Integration role: baseline functional verification of striped logical capacity and data integrity. Risks/study notes: depends entirely on helper defaults for fio pattern, verification mode, and cleanup.
