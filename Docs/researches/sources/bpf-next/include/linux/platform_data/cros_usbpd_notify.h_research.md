# Research: sources/bpf-next/include/linux/platform_data/cros_usbpd_notify.h

Source group: `group-003800-aa2db1d5cd44`
Grouped report: `Docs/researches/groups/group-003800-aa2db1d5cd44_research.md`

## `sources/bpf-next/include/linux/platform_data/cros_usbpd_notify.h`
- Tiny notifier API for ChromeOS USB-PD events.
- Important symbols: `cros_usbpd_register_notify()` and `cros_usbpd_unregister_notify()`.
- Dependency is only `<linux/notifier.h>`.
- Integration role: provides a global registration surface for listeners that want USB-PD notifications sourced from ChromeOS EC/PD code.
- Risks/study notes: no event payload or notifier semantics are described here, so callers must rely on the implementation and notifier contract elsewhere.
