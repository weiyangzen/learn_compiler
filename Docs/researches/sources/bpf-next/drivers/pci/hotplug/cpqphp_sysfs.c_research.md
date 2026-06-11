# Research: sources/bpf-next/drivers/pci/hotplug/cpqphp_sysfs.c

Source group: `group-002956-e8f3e5ebe53f`
Grouped report: `Docs/researches/groups/group-002956-e8f3e5ebe53f_research.md`

## `sources/bpf-next/drivers/pci/hotplug/cpqphp_sysfs.c`
- Purpose: exposes cpqphp debug state through `debugfs` despite the filename saying `sysfs`. It renders controller free-resource lists and per-slot assigned-resource lists into a read-only file per controller.
- Important symbols/configuration: `show_ctrl()` prints controller free pools; `show_dev()` prints assigned resources by walking `ctrl->slot` and resolving `pci_func` state via `cpqhp_slot_find()`; `cpqhp_initialize_debugfs()`, `cpqhp_create_debugfs_files()`, and matching teardown helpers manage the `debugfs` directory/file lifecycle. `MAX_OUTPUT` is fixed at `4*PAGE_SIZE`.
- Dependencies: uses `debugfs_create_dir/file`, `fixed_size_llseek`, `simple_read_from_buffer`, and controller/resource/slot structures from `cpqphp.h`. Synchronization is local via `cpqphp_mutex` only around file-open snapshot creation.
- Integration role: pure observability layer. It does not mutate hotplug state; it snapshots current resource accounting so operators or developers can inspect how the cpqphp allocator sees free versus assigned windows.
- Risks: output generation uses `sprintf()` without explicit bounds checks against `MAX_OUTPUT`; each list is truncated to 11 entries, but many slots can still overrun the staging buffer. Snapshot consistency is only guaranteed during `open()`, not across the whole hotplug subsystem, so stale-but-safe reads are possible.
- Study notes: the file interface is intentionally simple: allocate a prebuilt text blob on `open()`, serve it through `read()`, free it on `release()`. That makes inspection low-risk but not scalable.
