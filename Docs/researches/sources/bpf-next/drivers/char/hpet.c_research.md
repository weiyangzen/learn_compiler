# Research: sources/bpf-next/drivers/char/hpet.c

Source group: `group-001083-cffe1378da0e`
Grouped report: `Docs/researches/groups/group-001083-cffe1378da0e_research.md`

## `sources/bpf-next/drivers/char/hpet.c`
- Purpose: Full HPET userspace driver exposing `/dev/hpet`, polling/read/ioctl, async notification, optional MMAP, ACPI discovery, and per-timer interrupt setup.
- Important symbols: `struct hpet_dev` and `struct hpets` model timer instances and blocks; `hpet_interrupt()` maintains periodic/non-periodic behavior; `hpet_ioctl_common()` implements `HPET_*` ABI; `hpet_alloc()` registers discovered HPET blocks; `hpet_acpi_probe()` walks `_CRS`.
- Dependencies: ACPI resources and GSI registration, MMIO HPET register definitions from `<linux/hpet.h>`, miscdevice/sysctl infrastructure, compat ioctl path, optional `CONFIG_HPET_MMAP`.
- Integration role: User-facing bridge from ACPI-described HPET hardware to a character device with timer allocation, interrupt routing, calibration, and frequency control.
- Risks: Large shared-state surface under spinlock/mutex; interrupt routing logic depends on platform IRQ model; calibration and comparator programming are timing-sensitive; resource lifetime is complex and module metadata is commented out.
- Study notes: `hpet_open()` allocates the first unopened timer across all HPET blocks, not a specific minor; frequency requests above `hpet_max_freq` require `CAP_SYS_RESOURCE`.
