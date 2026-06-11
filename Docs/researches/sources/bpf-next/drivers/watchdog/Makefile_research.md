# Research: sources/bpf-next/drivers/watchdog/Makefile

Source group: `group-003512-eda5cdc6947e`
Grouped report: `Docs/researches/groups/group-003512-eda5cdc6947e_research.md`

## `sources/bpf-next/drivers/watchdog/Makefile`
- Purpose: build map from `CONFIG_*` symbols to watchdog core objects and individual driver objects.
- Core composition: `watchdog.o` is an aggregate made from `watchdog_core.o` and `watchdog_dev.o`, with optional `watchdog_pretimeout.o` and `watchdog_hrtimer_pretimeout.o`.
- Governor objects: `pretimeout_noop.o` and `pretimeout_panic.o` are standalone objects selected by dedicated config symbols.
- Driver integration: each `obj-$(CONFIG_...) += file.o` line wires the corresponding Kconfig symbol to a module/built-in object. `octeon-wdt` is the visible multi-object exception via `octeon-wdt-y := ...`.
- Organization: comments mirror Kconfig’s architecture/grouping sections, which helps locate drivers but has no build effect.
- Risks: symbol/file mismatches would silently break inclusion; this file is also the source of final module names where they differ from Kconfig prose. Ordering only matters for composite objects, not for most standalone drivers.
- Study notes: use this file to confirm whether a driver uses the watchdog core framework or older miscdevice-style code only indirectly; framework users still usually appear here as one object.
