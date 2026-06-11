# Research: sources/bpf-next/drivers/dca/dca-sysfs.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dca/dca-sysfs.c`
- Sysfs/class support for DCA providers and requesters.
- Important symbols: `dca_class`, `dca_idr`, `dca_sysfs_add_provider()`, `dca_sysfs_remove_provider()`, `dca_sysfs_add_req()`, and `dca_sysfs_init()/exit()`.
- Integration role: exposes DCA topology under a `dca` class by creating provider devices (`dcaN`) and requester devices (`requesterN`).
- Risks / study notes: requester naming uses a static monotonically increasing `req_count`, not slot or provider-local naming, so names are not stable across remove/readd. Provider ids are IDR-managed and cleaned up on class removal.
