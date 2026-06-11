# Research: sources/bpf-next/tools/testing/selftests/damon/damos_quota.py

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/damos_quota.py`
Purpose: verifies DAMOS byte quota enforcement and corresponding `qt_exceeds` stats. Important symbols: one scheme with `DamosQuota(sz=1MiB, reset_interval_ms=100)`, loops calling `update_schemes_tried_bytes()` and `update_schemes_stats()`, then checks every collected `tried_bytes` sample. Dependencies: `_damon_sysfs`, `./access_memory`, DAMON quota/stat update support. Integration role: functional quota test for limiting work per interval. Risks: no explicit cleanup on success/failure besides process termination; assumes observed `tried_bytes` should never exceed quota, which is a strong ABI claim. Study notes: the test separately validates that `qt_exceeds` is at least as large as the count of samples exactly at the quota boundary.
