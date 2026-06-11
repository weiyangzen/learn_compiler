# Research: sources/bpf-next/tools/cgroup/memcg_shrinker.py

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/cgroup/memcg_shrinker.py`
- Purpose: prints the largest memcg shrinkers by scanning cgroup and debugfs shrinker state.
- Important symbols: `scan_cgroups()`, `scan_shrinkers()`, `main()`.
- Dependencies/integration: plain Python over `/sys/fs/cgroup` and `/sys/kernel/debug/shrinker`; correlates shrinker count entries by inode number.
- Risks/study notes: simple and effective, but assumes debugfs format stability and accessible mount points. Unknown inode mappings are surfaced as `"unknown"` rather than treated as hard errors.
