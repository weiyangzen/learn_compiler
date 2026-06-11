# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stripe_03.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stripe_03.sh`
Purpose: stripe verify test with explicit queue count `-q 2`. Important symbols: `_add_ublk_dev -q 2 -t stripe ...` and `_run_fio_verify_io --size=512M`. Integration role: adds multi-queue coverage to the stripe baseline. Risks/study notes: queueing behavior is only exercised via helper defaults; no direct inspection of per-queue effects appears here.
