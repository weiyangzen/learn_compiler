# Research: sources/bpf-next/drivers/dma/idxd/cdev.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idxd/cdev.c`
Userspace character-device path for IDXD work queues, including per-open PASID/SVA context management, sysfs accounting, descriptor submission, mmap of portals, poll support, and cdev lifecycle. Important symbols are `struct idxd_user_context`, `idxd_cdev_open()/release()/mmap()/write()/poll()`, per-file child devices on the `dsa` bus, PASID xarray tracking, and `idxd_copy_cr()` for copying faulted completion records back into user address space. Integration role is to expose user work queues after `idxd_user_drv_probe()` enables a WQ and adds a cdev. Main risks are security-sensitive: portal mmap gating depends on `user_submission_safe` and `CAP_SYS_RAWIO`, submission validates opcode/alignment but still relies on PASID/SVA correctness, and teardown must carefully drain PASID-scoped in-flight work.
