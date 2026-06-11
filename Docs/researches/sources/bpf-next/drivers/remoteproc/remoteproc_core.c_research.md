# Research: sources/bpf-next/drivers/remoteproc/remoteproc_core.c

Source group: `group-003137-195cb0233001`
Grouped report: `Docs/researches/groups/group-003137-195cb0233001_research.md`

## `sources/bpf-next/drivers/remoteproc/remoteproc_core.c`
- Central lifecycle manager for `struct rproc`: alloc/register (`rproc_alloc`, `rproc_add`), boot/attach (`rproc_boot`, `rproc_attach`), stop/detach (`rproc_shutdown`, `rproc_detach`), crash handling/recovery, resource-table parsing, carveout/mapping bookkeeping, and global registration via `rproc_list`.
- Important symbols: `rproc_handle_resources()` dispatches `RSC_CARVEOUT`/`RSC_DEVMEM`/`RSC_TRACE`/`RSC_VDEV`; `rproc_da_to_va()` is the core DA→CPU translation path; `rproc_alloc_carveout()` and `rproc_resource_cleanup()` own most memory/IOMMU lifetime; `rproc_start()` and `__rproc_attach()` are the final transition points to `RPROC_RUNNING`/`RPROC_ATTACHED`.
- Dependencies: firmware API, ELF helpers through ops defaults, IOMMU API, DMA coherent allocation, platform devices for `rproc-virtio`, debugfs/sysfs/cdev helpers, panic notifier, workqueue recovery path, and remoteproc ops hooks from platform drivers.
- Integration role: platform drivers fill `rproc_ops`; core supplies default ELF loader/parsers if `.load` is absent, allocates resources from firmware resource tables, starts subdevices, and exposes the common control surface to sysfs/debugfs/users.
- Risks: resource tables are mutable and copied/reset in multiple states (`clean_table`, `cached_table`, `table_ptr`), so detach/stop paths are subtle; `rproc_handle_vdev()` reads `ARRAY_SIZE(rvdev->vring)` before `rvdev` is initialized, which is safe only because `ARRAY_SIZE` is compile-time; 32-bit truncation warnings on DMA/PA writes to resource tables show address-width assumptions; cleanup is list-driven, so partially initialized entries must stay consistent.
- Study notes: trace the boot path as `rproc_boot -> request_firmware -> rproc_fw_boot -> rproc_handle_resources -> rproc_alloc_registered_carveouts -> rproc_start`; for attach mode, compare with `rproc_set_rsc_table()` and the detach-specific resource-table reset logic.
