# Research: sources/bpf-next/drivers/hwtracing/coresight/ultrasoc-smb.c

Source group: `group-001904-52fab8b140af`
Grouped report: `Docs/researches/groups/group-001904-52fab8b140af_research.md`

## `sources/bpf-next/drivers/hwtracing/coresight/ultrasoc-smb.c`
- Purpose: UltraSoC/Siemens SMB sink driver using a hardware circular buffer in system memory, exposed both as a CoreSight sink and as a misc device for direct reads.
- Important symbols: `smb_update_data_size()`, `smb_update_read_ptr()`, `smb_reset_buffer()`, file ops `smb_open/read/release`, sink ops `smb_enable()/disable()`, perf copy path `smb_sync_perf_buffer()` / `smb_update_buffer()`, ACPI DSM-based inport enable/disable.
- Dependencies/integration: CoreSight sink registration, perf AUX sink config via `cs_buffers`, miscdevice user API, ACPI DSM (`ULTRASOC_SMB_DSM_UUID`) to toggle upstream hardware path, and register definitions in `ultrasoc-smb.h`.
- Risks/study notes: sysfs/perf/direct-read modes are mutually serialized with `reading`, `refcnt`, and `pid`. Buffer management is simple ring-buffer logic, but note that the hardware write pointer register is read-only, so software advances by programming only the read pointer.
