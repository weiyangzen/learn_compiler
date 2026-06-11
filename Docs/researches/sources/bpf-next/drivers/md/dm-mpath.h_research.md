# Research: sources/bpf-next/drivers/md/dm-mpath.h

Source group: `group-002080-9bacbc7e24f8`
Grouped report: `Docs/researches/groups/group-002080-9bacbc7e24f8_research.md`

## `sources/bpf-next/drivers/md/dm-mpath.h`
- Purpose: shared multipath header defining the path object seen by path selectors and hardware-handler completion API.
- Important symbols: `struct dm_path { struct dm_dev *dev; void *pscontext; }` and `dm_pg_init_complete()` declaration.
- Dependencies/integration: included by selector infrastructure; `pscontext` is reserved for selector-private per-path data.
- Risks/study notes: tiny file, but it defines the contract boundary between multipath core and selector modules, so the minimalism is intentional.
