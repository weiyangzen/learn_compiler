# Research: sources/bpf-next/mm/damon/sysfs-common.h

Source group: `group-003996-d3ee67334751`
Grouped report: `Docs/researches/groups/group-003996-d3ee67334751_research.md`

## `sources/bpf-next/mm/damon/sysfs-common.h`
- Purpose: shared declarations for DAMON sysfs objects, locking, and cross-file helper APIs.
- Important symbols/config: `damon_sysfs_lock`, `struct damon_sysfs_ul_range`, `struct damon_sysfs_schemes`, and exported helpers such as `damon_sysfs_add_schemes()` and `damos_sysfs_populate_region_dir()`.
- Dependencies: `linux/damon.h` and `linux/kobject.h`.
- Integration role: interface contract between the generic sysfs tree (`sysfs.c`) and scheme-specific sysfs implementation (`sysfs-schemes.c`).
- Risks: this header exposes opaque struct names like `damon_sysfs_scheme` without definitions here, so users must rely on the owning C files for layout/lifetime rules.
- Study notes: the function list reveals the control flow split: create sysfs objects first, then translate them into live DAMON contexts/schemes later.
