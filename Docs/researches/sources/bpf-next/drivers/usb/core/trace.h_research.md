# Research: sources/bpf-next/drivers/usb/core/trace.h

Source group: `group-003405-8fc9e7817a94`
Grouped report: `Docs/researches/groups/group-003405-8fc9e7817a94_research.md`

## `sources/bpf-next/drivers/usb/core/trace.h`
- Purpose: declares usbcore trace events for logging selected `usb_device` lifecycle/state transitions.
- Important symbols: event class `usb_core_log_usb_device` and concrete events `usb_set_device_state` and `usb_alloc_dev`.
- Dependencies: Linux tracepoint macros, `usb_speed_string()`, `usb_state_string()`, and `dev_name()`.
- Integration role: provides structured tracing for device name, speed, state, available bus power, and authorization status without hardcoding printk paths.
- Risks: current coverage is narrow; only two events are defined in this subset.
- Study notes: trace output format is `"usb %s speed %s state %s %dmA [%s]"`, which is useful when correlating enumeration and authorization changes.
