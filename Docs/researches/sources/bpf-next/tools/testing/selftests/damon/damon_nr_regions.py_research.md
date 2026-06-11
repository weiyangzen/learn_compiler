# Research: sources/bpf-next/tools/testing/selftests/damon/damon_nr_regions.py

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/damon_nr_regions.py`
Purpose: verifies DAMON honors configured `min_nr_regions`/`max_nr_regions`, including after an online `commit()`. Important symbols: `test_nr_regions()`, spawning `access_memory_even`, `update_schemes_tried_regions()`, and post-commit retuning of `DamonAttrs`. Dependencies: `_damon_sysfs`, generated helper binary `./access_memory_even`, and DAMON sysfs support. Integration role: functional test for region splitting/merging bounds in monitoring results. Risks: timing-based sampling (`sleep(0.1)`, `sleep(3)`, `sleep(0.3)`) can be flaky across systems; the process is terminated without `wait()`. Study notes: the online retune case is the most interesting one because it checks that changed limits take effect after `commit()`.
