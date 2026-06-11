# Research: sources/bpf-next/tools/testing/selftests/damon/sysfs_update_removed_scheme_dir.sh

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/sysfs_update_removed_scheme_dir.sh`
Purpose: regression test that updating scheme stats or tried regions after removing the scheme sysfs directory does not trigger a kernel BUG. Important symbols: explicit sysfs setup of one vaddr target and one scheme, `dmesg -C`, removal by writing `0` to `nr_schemes`, then state writes `update_schemes_stats` and `update_schemes_tried_regions` followed by `dmesg | grep -q BUG`. Dependencies: root, DAMON admin sysfs, accessible kernel log. Integration role: protects against use-after-free or stale-directory update paths in DAMON sysfs handling. Risks: clears global `dmesg`; BUG detection is substring-based and may miss non-BUG failures or be noisy on shared systems. Study notes: this is a pure crash-regression test, not a semantic-value test.
