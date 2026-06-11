# Research: sources/bpf-next/drivers/net/pse-pd/Makefile

Source group: `group-002704-b749fba95177`
Grouped report: `Docs/researches/groups/group-002704-b749fba95177_research.md`

## `sources/bpf-next/drivers/net/pse-pd/Makefile`
- Purpose: Build wiring for the PSE subsystem and controller drivers.
- Important symbols/configuration: `pse_core.o` is built with `CONFIG_PSE_CONTROLLER`; individual controller objects are gated by their own configs.
- Dependencies: Mirrors the Kconfig symbols directly.
- Integration role: Shows that the framework core is a separate object from controller implementations, and that each controller driver is independently loadable.
- Risks/study notes: `pse_core.o` is only built when the top-level framework is enabled, so driver objects rely on that symbol relationship rather than selecting it themselves.
