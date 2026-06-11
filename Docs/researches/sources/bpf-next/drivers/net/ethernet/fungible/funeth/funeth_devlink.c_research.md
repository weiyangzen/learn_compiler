# Research: sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_devlink.c

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funeth/funeth_devlink.c`
- Purpose: minimal devlink wrapper layer for `funeth`.
- Important symbols/config: empty `struct devlink_ops fun_dl_ops`; thin wrappers `fun_devlink_alloc/free/register/unregister`.
- Dependencies/integration: allocates devlink private storage sized as `struct fun_ethdev`, so devlink is also the allocator/container for the driver’s top-level object.
- Risks/study notes: behavior is intentionally minimal here; any substantive devlink params, reporters, or reload flows must live elsewhere or are not implemented in this subset.
