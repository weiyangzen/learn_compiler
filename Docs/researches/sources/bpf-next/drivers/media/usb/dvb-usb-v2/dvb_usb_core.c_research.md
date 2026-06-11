# Research: sources/bpf-next/drivers/media/usb/dvb-usb-v2/dvb_usb_core.c

Source group: `group-002247-51405d1538a4`
Grouped report: `Docs/researches/groups/group-002247-51405d1538a4_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb-v2/dvb_usb_core.c`
- Purpose: main dvb-usb-v2 framework implementation: probe/init/exit, firmware download, I2C adapter registration, RC setup/polling, adapter/DVB/media-device setup, feed start/stop, suspend/resume, and frontend power/wrapper logic.
- Important symbols/config: `dvb_usbv2_probe()` builds `struct dvb_usb_device`, handles warm/cold firmware state, and calls `dvb_usbv2_init()`; `dvb_usbv2_adapter_init()` instantiates adapters and PID-filter policy; `dvb_usb_start_feed()` / `dvb_usb_stop_feed()` coordinate stream URBs, hardware PID filters, and device `streaming_ctrl`; `dvb_usb_fe_init()` / `dvb_usb_fe_sleep()` wrap frontend ops to synchronize power state and active FE tracking.
- Dependencies/integration: uses `dvb_usb_common.h`, media-controller APIs, RC core, firmware APIs, and all callback tables defined by leaf drivers through `dvb_usb_device_properties`.
- Risks: teardown/init ordering is subtle; `dvb_usbv2_adapter_exit()` calls DVB exit before frontend exit, which means driver detach callbacks must tolerate that ordering; power reference counting via `d->powered` assumes balanced frontend/core paths; suspend/resume only handles active frontends.
- Study notes: this is the most important integration file in the subset; leaf drivers mainly provide transport/attach logic, while this file owns nearly all lifecycle state transitions and demux/stream orchestration.
