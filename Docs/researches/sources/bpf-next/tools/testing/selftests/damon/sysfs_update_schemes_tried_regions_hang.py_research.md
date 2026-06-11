# Research: sources/bpf-next/tools/testing/selftests/damon/sysfs_update_schemes_tried_regions_hang.py

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/sysfs_update_schemes_tried_regions_hang.py`
Purpose: regression reproducer for hangs during repeated `update_schemes_tried_bytes()` while monitoring a short-lived process with an extreme access-pattern threshold. Important symbols: child `sleep 2`, one vaddr context/target, one scheme with `nr_accesses=[200, 200]`, and a tight loop updating tried bytes until the child exits. Dependencies: `_damon_sysfs`, DAMON sysfs. Integration role: checks that the update path returns promptly and does not deadlock/hang under this configuration. Risks: despite the filename mentioning tried regions, the code calls `update_schemes_tried_bytes()`; that mismatch is worth noting when studying failures. Study notes: success is silent; any returned error or hang is the signal of regression.
