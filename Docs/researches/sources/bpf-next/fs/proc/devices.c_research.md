# Research: sources/bpf-next/fs/proc/devices.c

Source group: `group-003652-a4983298a27f`
Grouped report: `Docs/researches/groups/group-003652-a4983298a27f_research.md`

## `sources/bpf-next/fs/proc/devices.c`
- Purpose: seqfile producer for `/proc/devices`, enumerating registered character and block device major numbers.
- Important symbols: `devinfo_show()`, `devinfo_start()/next()/stop()`, `devinfo_ops`, `proc_devices_init()`.
- Dependencies: `chrdev_show()`, optional `blkdev_show()`, and the compile-time major-number limits `CHRDEV_MAJOR_MAX` and `BLKDEV_MAJOR_MAX`.
- Integration role: exports the device-major registry as a proc text file.
- Risks: low; the interface is read-only and iteration is straightforward.
- Study notes: the iterator walks an integer range, not a dynamic list; it prints section headers when the position crosses from char to block majors.
