# Research: sources/bpf-next/tools/testing/selftests/damon/drgn_dump_damon_status.py

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/damon/drgn_dump_damon_status.py`
Purpose: drgn-based introspection tool that walks live DAMON kernel structures and serializes context status to JSON. Important symbols: converters `*_to_dict()`, linked-list walkers using `list_for_each_entry`, `scheme_to_dict()`, `damon_ctx_to_dict()`, and `main()` that finds a kdamond via `find_task(...).worker_private`. Dependencies: drgn, kernel debuginfo/type visibility, DAMON struct layouts, and a live kernel target. Integration role: oracle for Python tests like `sysfs.py` and `sysfs_no_op_commit_break.py` to confirm sysfs commits actually materialize in kernel objects. Risks: tightly coupled to internal kernel structure names/fields, so it is more version-fragile than sysfs-based tests; typo branch `'hugeapge_size'` suggests one filter dump path may never match intended spelling. Study notes: this script bridges external ABI tests to internal state verification, making it unusually introspective for selftests.
