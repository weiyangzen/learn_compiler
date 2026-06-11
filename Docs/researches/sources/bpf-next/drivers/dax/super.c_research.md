# Research: sources/bpf-next/drivers/dax/super.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/super.c`
- DAX core object/lifetime layer. Implements `struct dax_device`, inode/superblock plumbing, character-device minor allocation, holder semantics, cache-flush helpers, direct-access dispatch, and DAX bus initialization.
- Important symbols: `alloc_dax()`, `put_dax()`, `kill_dax()`, `run_dax()`, `dax_set_ops()`, `dax_direct_access()`, `fs_dax_get()` / `fs_dax_get_by_bdev()`, and the `dax_core_init()` initcall.
- Dependencies / integration: this is the shared runtime substrate used by all DAX backends. `bus.c` allocates devices on top of it; `device.c` and `fsdev.c` bind backend behavior; filesystems and block holders use exported holder APIs.
- Risks / study notes: liveness is SRCU-based and easy to misuse; `kill_dax()` must run before final inode teardown. Holder exclusivity is enforced via `cmpxchg`. `dax_set_ops()` enables late backend specialization, which fsdev relies on.
