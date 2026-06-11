# Research: sources/bpf-next/tools/testing/selftests/damon/damos_tried_regions.py

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/damos_tried_regions.py`
Purpose: checks that tried-region collection reflects at least the workload’s spatial granularity for an even-access pattern. Important symbols: spawn `access_memory_even` with 14 regions, repeatedly call `update_schemes_tried_regions()`, collect sample counts, and inspect the median sample. Dependencies: `_damon_sysfs`, helper binary, DAMON tried-region updates. Integration role: coarse end-to-end validation that DAMON does not over-merge away all distinct regions in this workload. Risks: the failure path uses `'\n'.join(collected_nr_regions)` on integers, which would itself error; process termination lacks `wait()`. Study notes: the test uses the 50th percentile count rather than a single sample to reduce timing noise.
