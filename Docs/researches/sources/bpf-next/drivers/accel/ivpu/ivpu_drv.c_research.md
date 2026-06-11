# Research: sources/bpf-next/drivers/accel/ivpu/ivpu_drv.c

Source group: `group-001013-683d475e91b2`
Grouped report: `Docs/researches/groups/group-001013-683d475e91b2_research.md`

## `sources/bpf-next/drivers/accel/ivpu/ivpu_drv.c`
- Purpose: top-level driver implementation: module params, DRM file lifecycle, IOCTL table, boot/shutdown sequencing, PCI probe/remove, IRQ setup, and device bring-up/teardown.
- Important symbols: module params (`dbg_mask`, `pll_*_ratio`, `sched_mode`, `disable_mmu_cont_pages`, `force_snoop`), user-limit tracking, `ivpu_open()/ivpu_postclose()`, `ivpu_get_param_ioctl()`, `ivpu_boot()/ivpu_shutdown()`, `ivpu_dev_init()/ivpu_dev_fini()`, PCI ID table, and `module_pci_driver`.
- Dependencies/integration: central coordinator over FW, MMU, IPC, PM, GEM, jobs, sysfs, debugfs, and hardware layers; exposes UAPI via DRM ioctl descriptors.
- Risks/study notes: teardown order is intricate and intentionally flushes IRQ/recovery/context work before power-down. `ivpu_wait_for_ready()` spins on boot IPC with timeout and special-cases `IVPU_TEST_MODE_FW_TEST`. File-private lifetime is refcounted to let userspace close FDs while work is still in flight.
