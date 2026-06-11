# Research: sources/bpf-next/drivers/cxl/core/memdev.c

Source group: `group-001253-40bdafa203ae`
Grouped report: `Docs/researches/groups/group-001253-40bdafa203ae_research.md`

## `sources/bpf-next/drivers/cxl/core/memdev.c`
- Implements the `cxl_memdev` device model: character device lifetime, sysfs attributes, ioctl dispatch, poison/debug helpers, firmware upload plumbing, sanitize notifier setup, and optional attachment to higher-level drivers.
- Important symbols include the teardown/serialization lock `cxl_memdev_rwsem`, the device type `cxl_memdev_type`, ioctl path (`cxl_memdev_ioctl()`, `__cxl_memdev_ioctl()`), sysfs groups for base/ram/pmem/security attributes, firmware upload ops (`cxl_memdev_fw_ops`), and helpers that mark mailbox commands exclusive to the kernel (`set_exclusive_cxl_commands()`, `clear_exclusive_cxl_commands()`).
- Integration role: bridges mailbox/state from `mbox.c` into a user-visible `/dev/cxl/...` node and sysfs tree, surfaces security controls via `cxl_mem_sanitize()`, exposes poison injection/clear/list trigger helpers used by debug or tracing flows, and creates memdev instances via `__devm_cxl_add_memdev()`.
- Risks/study notes: many sysfs files are capability-driven and disappear unless poison/security/fw support was discovered; shutdown detaches `cxlmd->cxlds` under `cxl_memdev_rwsem`, so consumers must always re-check the pointer under lock; firmware upload assumes offline activation only and chunks mailbox transfers on payload-size/alignment rules.
