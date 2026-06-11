# Research: sources/bpf-next/drivers/dax/fsdev.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/dax/fsdev.c`
- Alternate devdax backend aimed at FS-DAX consumers rather than raw mmap. It intentionally leaves folios order-0 and installs `dax_operations` suitable for filesystem/iomap paths.
- Important symbols: `dev_dax_ops`, `fsdev_pagemap_ops`, `fsdev_clear_folio_state()`, `fsdev_dax_probe()`, and `dax_set_ops()` / `dax_holder_notify_failure()` integration.
- Dependencies / integration: binds as `DAXDRV_FSDEV_TYPE`, uses the same DAX bus objects as `device.c`, but exposes filesystem-style direct-access, recovery-write, and memory-failure callbacks.
- Risks / study notes: this file adds behavior not present in classic device-dax, including stale folio-state cleanup to interoperate with rebinding from `device_dax`. `virt_addr` / `cached_size` assumptions depend on the device being non-resizable while bound. The `dev_dax->pgmap[0]` access in offset detection deserves scrutiny.
