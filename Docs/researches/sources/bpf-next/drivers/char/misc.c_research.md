# Research: sources/bpf-next/drivers/char/misc.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/misc.c`
- Purpose: generic misc-device registry for drivers that want a character device on major `MISC_MAJOR` without owning a dedicated major.
- Important symbols: global `misc_list`, `misc_mtx`, `misc_minors_ida`; `misc_register()` allocates/checks minors and creates the device; `misc_deregister()` tears it down; `misc_open()` finds the registered device, swaps in its `fops`, and optionally autoloads fixed-minor drivers.
- Configuration/dependencies: optional `/proc/misc` support under `CONFIG_PROC_FS`; uses IDA for minor allocation, device core/class APIs, module autoload via `request_module`.
- Integration role: foundational infrastructure used by many drivers in this directory (`nvram`, `sonypi`, `powernv-op-panel`, `ps3flash`, etc.); `misc_devnode()` also applies per-device mode and nodename policy.
- Risks/study notes: device identity is list-based and protected by a single mutex; dynamic minors come from `MISC_DYNAMIC_MINOR+1..MINORMASK`, so tests around collisions and leaks matter; registration errors must free reserved minors correctly.
