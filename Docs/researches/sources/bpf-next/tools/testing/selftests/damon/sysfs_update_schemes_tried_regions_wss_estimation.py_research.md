# Research: sources/bpf-next/tools/testing/selftests/damon/sysfs_update_schemes_tried_regions_wss_estimation.py

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/sysfs_update_schemes_tried_regions_wss_estimation.py`
Purpose: selftest for DAMON sysfs “tried bytes” as a working-set-size estimator. `pass_wss_estimation()` launches `./access_memory`, builds a `_damon_sysfs.Kdamonds` tree targeting that PID, repeatedly calls `update_schemes_tried_bytes()`, then checks 50th/75th percentile error against a 20% threshold; the main loop doubles region size from 10 MiB to 160 MiB to work around TLB coverage hiding accesses. Risk/study note: strongly timing- and platform-dependent, and it hard-exits on any control failure.
