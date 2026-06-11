# Research: sources/bpf-next/drivers/mtd/mtdcore.c

Source group: `group-002333-da3e6454fa68`
Grouped report: `Docs/researches/groups/group-002333-da3e6454fa68_research.md`

## `sources/bpf-next/drivers/mtd/mtdcore.c`
- Purpose: central MTD core for device registration, lifetime/refcounting, sysfs/debugfs/proc exposure, nvmem integration, notifier delivery, and almost all generic MTD wrapper APIs.
- Key symbols/config: `add_mtd_device()`/`del_mtd_device()` manage the global `idr` and `mtd_class`; `mtd_device_parse_register()` is the main convenience path for defaults, OTP nvmem, partition parsing, optional virtual concat, and reboot notifier hookup; wrapper APIs implement erase/read/write/OOB/OTP/lock/badblock operations, including SLC-on-MLC emulation and ECC-stat propagation.
- Dependencies/integration/risk: this file is the hub for `mtdchar`, blktrans, partitions, nvmem, OF, debugfs, and reboot handling. Study note: understanding `mtd_get_master()`, partition offset translation, and reference/lifetime rules here is essential before changing any higher-level MTD frontend.
