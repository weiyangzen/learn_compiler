# Research: sources/bpf-next/drivers/s390/char/vmur.h

Source group: `group-003155-d530593f24c0`
Grouped report: `Docs/researches/groups/group-003155-d530593f24c0_research.md`

## `sources/bpf-next/drivers/s390/char/vmur.h`
- Purpose: shared declarations for the vmur driver.
- Important symbols/config: device-class constants, packed `struct file_control_block`, `struct urdev`, `struct urfile`, `NUM_MINORS`, `MAX_RECS_PER_IO`, `FILE_RECLEN_OFFSET`.
- Dependencies/integration/risks/study notes: this header encodes VM spool-file layout assumptions and the device/file objects used across probe/open/I/O code; the packed file-control-block fields and magic offset `4064` are ABI-sensitive study points.
