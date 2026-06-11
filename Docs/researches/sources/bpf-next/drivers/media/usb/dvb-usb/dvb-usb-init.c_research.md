# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb-init.c

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dvb-usb-init.c`
- Purpose: master lifecycle manager for DVB-USB devices: discover cold/warm state, optionally load firmware, allocate device/adapters, initialize power/I2C/DVB/frontend/remote subsystems, and tear everything down.
- Important symbols: module params `dvb_usb_debug`, `dvb_usb_disable_rc_polling`, `dvb_usb_force_pid_filter_usage`; `dvb_usb_adapter_init/exit`; `dvb_usb_init/exit`; `dvb_usb_find_device`; exported `dvb_usb_device_power_ctrl`, `dvb_usb_device_init`, `dvb_usb_device_exit`.
- Dependencies: all generic library submodules via `dvb-usb-common.h`; device property arrays from concrete drivers; USB descriptor matching; firmware helper.
- Integration role: core orchestration layer of the framework. Every concrete driver eventually calls `dvb_usb_device_init`, which uses the property tables to perform the rest.
- Risks: adapter init error path only frees `adap->priv`, not per-frontend priv allocations visible in this function; device detection depends on static cold/warm ID tables and optional `identify_state`; PID-filter policy changes based on USB speed and module param.
- Study notes: this file is the best entry point for understanding the framework architecture end-to-end.
