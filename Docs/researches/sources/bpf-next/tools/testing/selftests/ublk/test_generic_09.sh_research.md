# Research: sources/bpf-next/tools/testing/selftests/ublk/test_generic_09.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_09.sh`
Purpose: exercises auto buffer registration fallback on the null target under fio load. Important symbols: `_add_ublk_dev -t null -z --auto_zc --auto_zc_fallback`. Integration role: pairs with `ublk_null_buf_index()` intentionally returning invalid indices to force the fallback path. Study note: this is the explicit regression test for the fallback mechanism.
