# Research: sources/bpf-next/include/linux/serdev.h

Source group: `group-003810-a567e623297f`
Grouped report: `Docs/researches/groups/group-003810-a567e623297f_research.md`

## `sources/bpf-next/include/linux/serdev.h`
- Purpose: serial-device bus core public API, modeling UART-like controllers and attached client devices as a bus separate from TTY userspace.
- Important symbols/configuration: key objects are `struct serdev_device`, `struct serdev_controller`, their respective ops tables, open/close/read-write/modem-control helpers, registration APIs, and driver registration macros. `CONFIG_SERIAL_DEV_BUS`, `CONFIG_SERIAL_DEV_CTRL_TTYPORT`, `CONFIG_ACPI`, and `CONFIG_OF` gate major features and fallbacks.
- Dependencies/integration/risk/study notes: integrates with device model, termios, completions, mutexes, TTY-port bridging, ACPI UART resources, and OF lookup. Risks are async callback context rules (`receive_buf` may sleep, `write_wakeup` must not), config-dependent no-op/stub behavior, and lifetime coupling between controller and attached serdev. Study the device/controller split and the callback contracts first.
