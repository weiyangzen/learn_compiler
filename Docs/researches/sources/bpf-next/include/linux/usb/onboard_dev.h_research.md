# Research: sources/bpf-next/include/linux/usb/onboard_dev.h

Source group: `group-003821-2716c2542ffc`
Grouped report: `Docs/researches/groups/group-003821-2716c2542ffc_research.md`

## `sources/bpf-next/include/linux/usb/onboard_dev.h`
- Purpose: optional helper API for creating platform devices associated with onboard USB children.
- Important symbols: `onboard_dev_create_pdevs()` and `onboard_dev_destroy_pdevs()`.
- Dependencies/integration: used by USB core/host code when `CONFIG_USB_ONBOARD_DEV` is enabled; otherwise compiled as empty inline stubs.
- Risks/study notes: the API surface is tiny, so most behavior is elsewhere; the no-op stubs mean callers must tolerate “feature absent” without explicit failure.
