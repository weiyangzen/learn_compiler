# Research: sources/bpf-next/drivers/usb/mon/mon_main.c

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mon/mon_main.c`
- Purpose: usbmon core lifecycle and bus/reader registry, bridging USB core monitor callbacks to per-bus and global readers.
- Important symbols: global `mon_lock`, pseudo-bus `mon_bus0`, `mon_reader_add`/`mon_reader_del`, `mon_submit`/`mon_submit_error`/`mon_complete`, notifier `mon_nb`, and `mon_bus_init`/`mon_dissolve`.
- Dependencies/integration: registers `usb_mon_operations` with USB core, tracks `usb_bus` add/remove notifications, and initializes both text and binary frontends for each bus.
- Risks/study notes: monitor enable/disable is driven by reader counts and `ubus->monitored`; refcounting on `struct mon_bus` allows readers to outlive bus removal temporarily; teardown paths explicitly handle dissolved buses and potential outstanding opens.
