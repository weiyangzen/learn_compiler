# Research: sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/surestart-attributes.c

Source group: `group-003084-d40ce43392f5`
Grouped report: `Docs/researches/groups/group-003084-d40ce43392f5_research.md`

## `sources/bpf-next/drivers/platform/x86/hp/hp-bioscfg/surestart-attributes.c`
- Purpose: exposes HP Sure Start audit-log information through sysfs.
- Important symbols/config: WMI query types `HPWMI_SURESTART_GET_LOG_COUNT` and `HPWMI_SURESTART_GET_LOG`; files `audit_log_entry_count` and `audit_log_entries`; fixed `LOG_ENTRY_SIZE` 16 and `LOG_MAX_ENTRIES` 254.
- Dependencies/integration: uses the common WMI transport and attaches a sysfs group to the special Sure Start kobject created by `bioscfg.c`.
- Risks/study notes: the driver reads 128-byte records but only exposes the first 16 bytes of each; total output must fit a sysfs page, otherwise reads fail with `-EIO`; returned log entries are opaque binary blobs, not decoded events.
