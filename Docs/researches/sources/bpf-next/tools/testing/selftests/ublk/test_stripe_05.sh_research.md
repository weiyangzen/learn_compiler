# Research: sources/bpf-next/tools/testing/selftests/ublk/test_stripe_05.sh

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_stripe_05.sh`
Purpose: fio verify test for stripe target in user-copy mode. Important flags: `-t stripe -q 2 -u`; same 512 MiB logical size. Integration role: complements zero-copy and default-copy stripe paths. Risks/study notes: correctness depends on helper-provided fio verification, not on explicit in-script assertions.
