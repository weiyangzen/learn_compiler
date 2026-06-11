# Research: sources/bpf-next/drivers/s390/block/dasd_ioctl.c

Source group: `group-003153-bf3e1be73aca`
Grouped report: `Docs/researches/groups/group-003153-bf3e1be73aca_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_ioctl.c`
- Purpose: implements DASD block ioctls for enable/disable, quiesce/resume, abort/allow I/O, formatting, info queries, profiling, CMF access, ESE space release, and copy-pair swap.
- Important symbols/config: `dasd_ioctl`; helpers such as `dasd_ioctl_disable`, `dasd_ioctl_format`, `dasd_ioctl_information`, `dasd_set_read_only`, `dasd_biodasdinfo`; command handling for `BIODASD*` and `DASDAPIVER`.
- Dependencies/integration: depends on `dasd_device_from_gendisk`, discipline methods like `format_device`, `check_device_format`, `fill_info`, `copy_pair_swap`, block queue state, and CAP_SYS_ADMIN checks.
- Risks/study notes: `__dasd_ioctl_information` hides the partition-scan open from user-visible `open_count`; formatting mutates inode `i_blkbits` directly to keep later re-enable sane; visible bug risk in `dasd_release_space`: `if (!device->discipline->is_ese && !device->discipline->is_ese(device))` can dereference a NULL callback.
