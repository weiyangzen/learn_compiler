# Research: sources/bpf-next/drivers/watchdog/wafer5823wdt.c

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/wafer5823wdt.c`
Very old ICP Wafer 5823 watchdog driver using two configurable I/O ports, one to start/configure and one to stop/ping, with no autodetection. Important state is global `wdt_start`, `wdt_stop`, `timeout`, `wafwdt_is_open`, and helpers `wafwdt_{start,stop,ping}`; ioctl handling supports enable/disable, keepalive, and timeout changes directly against the ports. Integration is miscdevice plus reboot notifier and manual port reservation; the main risks are board-specific hardcoded defaults, no hardware probing/sanity checks beyond port ownership, and dependence on the magic-close legacy userspace contract.
