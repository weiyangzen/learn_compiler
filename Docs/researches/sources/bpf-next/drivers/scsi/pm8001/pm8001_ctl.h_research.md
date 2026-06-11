# Research: sources/bpf-next/drivers/scsi/pm8001/pm8001_ctl.h

Source group: `group-003250-3111ca8bafd4`
Grouped report: `Docs/researches/groups/group-003250-3111ca8bafd4_research.md`

## `sources/bpf-next/drivers/scsi/pm8001/pm8001_ctl.h`
- **Purpose:** Small control-path header for sysfs/flash support constants and one AAP1 log accessor helper.
- **Important symbols/config:** `IOCTL_BUF_SIZE`, `HEADER_LEN`, `BIOSOFFSET`/`BIOS_OFFSET_LIMIT`, flash status/error values (`FLASH_OK`, `FLASH_IN_PROGRESS`, `FAIL_*`), queue log constants (`IB_OB_READ_TIMES`, `SYSFS_OFFSET`), and queue-size macros for PM8001 vs PM80xx.
- **Dependencies:** Included by both control and hardware-interface code; constants shape payload chunking in firmware update/NVMD flows and sysfs log-dump iteration.
- **Integration role:** Defines the ABI expectations used by `pm8001_ctl.c` when slicing firmware images, reading BIOS version bytes, and walking queue/event-log memory. `pm8001_ctl_aap1_memmap()` abstracts the fixed 32-byte stride used by `aap_log`.
- **Risks:** Most values are hard-coded magic offsets/sizes with no self-description beyond names. `pm8001_ctl_aap1_memmap()` dereferences a raw `u32 *` from arbitrary `u8 *`, so correctness depends on mapped alignment and host endianness assumptions elsewhere.
- **Study notes:** Treat this as the “control-plane constants” companion to `pm8001_hwi.h`: it does not describe the MPI wire protocol, only the sysfs/flash helper layer built on top of it.
