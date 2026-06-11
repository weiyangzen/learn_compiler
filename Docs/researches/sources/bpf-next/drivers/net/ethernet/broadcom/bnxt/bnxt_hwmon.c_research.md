# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwmon.c

Source group: `group-002414-c0f6414ac788`
Grouped report: `Docs/researches/groups/group-002414-c0f6414ac788_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnxt/bnxt_hwmon.c`
- Purpose: exposes NIC temperature and thermal alarms through Linux hwmon/sysfs, backed by HWRM temperature queries.
- Important symbols/config: `bnxt_hwrm_temp_query()` fetches current temp and threshold support; `bnxt_hwmon_notify_event()` maps firmware thermal async events to hwmon alarm attributes; custom sysfs attrs `temp1_shutdown` and `temp1_shutdown_alarm` expose optional shutdown thresholds.
- Dependencies: hwmon core/sysfs APIs, PCI device ownership, HWRM helpers, and firmware thermal event/threshold bits from HSI.
- Integration role: optional subsystem initialized only when firmware supports temp monitoring; it translates asynchronous firmware thermal state into standard userspace-visible hwmon alarms.
- Risks: threshold support is cached in `bp->fw_cap` and per-device fields; partial firmware support must be handled carefully. Registration is intentionally torn down when access is denied/unsupported.
- Study notes: the visible/read callbacks are simple; the more important behavior is capability probing and event translation.
