# Research: sources/bpf-next/drivers/dax/device.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/device.c`
- Standard character-device devdax driver that maps differentiated memory directly to userspace with DAX faults.
- Important symbols: VMA validation helpers, fault handlers for PTE/PMD/PUD, `dax_get_unmapped_area()`, `dax_mmap_prepare()`, `dax_fops`, and `dev_dax_probe()`.
- Dependencies / integration: binds on the DAX bus to `DAXDRV_DEVICE_TYPE` devices allocated by `bus.c`; uses DAX core from `super.c` plus `dev_pagemap` memory hotplug/memremap APIs.
- Risks / study notes: mmap ABI is strict: shared mappings only, alignment must match device alignment, and `file_is_dax()` is required. Dynamic devices allocate their own `pgmap`. Static multi-range + prebuilt pgmap is rejected. The driver depends on `kill_dev_dax()` for safe teardown.
