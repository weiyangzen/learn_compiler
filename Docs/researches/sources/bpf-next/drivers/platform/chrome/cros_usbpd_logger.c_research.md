# Research: sources/bpf-next/drivers/platform/chrome/cros_usbpd_logger.c

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_usbpd_logger.c`
- Purpose: periodic logger for ChromeOS EC USB-PD charger events, printing decoded PD log entries to the kernel log.
- Important symbols: delayed work `log_work` polls up to `CROS_USBPD_MAX_LOG_ENTRIES`; `ec_get_log_entry()` issues `EC_CMD_PD_GET_LOG_ENTRY`; `cros_usbpd_print_log_entry()` decodes several event types and renders timestamps from EC-relative units.
- Dependencies/config: parent `cros_ec_dev`, RTC time conversion, ordered workqueue, PD log structures/macros from EC command headers.
- Integration role: observational sidecar driver; consumes EC log ring and exposes it only via `pr_info()`.
- Risks: logs are polled every 60s, so visibility is delayed; decoding is partial and event-type dependent; repeated scheduling occurs both in worker tail and resume path.
- Study notes: buffer sizing macros are conservative and tied to EC response structs; the main value is the event-specific formatting logic.
