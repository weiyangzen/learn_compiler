# Research: sources/bpf-next/tools/testing/selftests/ublk/test_recover_02.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_recover_02.sh`
Purpose: recovery test matrix equivalent to `test_recover_01.sh`, but for zero-copy mode. Important symbols: `_have_feature "ZERO_COPY"` and `-z` added to all target invocations. Integration role: validates recovery when registered-buffer state is involved. Risk: combines multiple moving parts, so failures may stem from either recovery or zero-copy resource cleanup.
