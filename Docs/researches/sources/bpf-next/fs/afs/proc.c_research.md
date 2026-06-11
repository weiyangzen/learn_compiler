# Research: sources/bpf-next/fs/afs/proc.c

Source group: `group-003525-bbc9052775a2`
Grouped report: `Docs/researches/groups/group-003525-bbc9052775a2_research.md`

## `sources/bpf-next/fs/afs/proc.c`
- Purpose: implements `/proc/net/afs` inspection and limited control surfaces.
- Important symbols/configuration: seqfile views for `cells`, `servers`, `sysname`, `stats`, per-cell `vlservers` and `volumes`, single views for `rootcell` and `addr_prefs`; write handlers `afs_proc_cells_write()`, `afs_proc_rootcell_write()`, `afs_proc_sysname_write()`.
- Dependencies: procfs helpers, seqfile network wrappers, RCU traversal of cell/server lists, address preference storage, and cell lookup/init paths.
- Integration role: operational observability and runtime configuration for preloading cells, setting workstation cell, sysname substitution, and address preference updates.
- Risks: write paths parse ad hoc text commands; visibility often depends on RCU snapshots and can race with live updates; `sysname` replacement must avoid recursion and invalid path components.
- Study notes: useful for understanding live in-memory topology because it prints cell state, VL state, fileserver probe results, and per-net statistics directly from internal objects.
