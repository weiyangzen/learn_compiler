# Research: sources/bpf-next/drivers/mux/Makefile

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/mux/Makefile`
- **Purpose:** Maps Kconfig symbols to object files for the mux subsystem.
- **Important symbols:** `mux-core-objs := core.o`; one object per concrete driver (`adg792a.o`, `adgs1408.o`, `gpio.o`, `mmio.o`).
- **Dependencies/integration:** `CONFIG_MULTIPLEXER` builds `mux-core.o`; individual driver symbols build separate modules or built-ins. This is the concrete link between Kconfig and runtime code.
- **Risks:** `mux-core.o` is keyed off `CONFIG_MULTIPLEXER`, not `CONFIG_MUX_CORE`; build/readers need to remember `MUX_CORE` selects `MULTIPLEXER`.
- **Study notes:** No multi-object driver composition besides the core alias; each driver is self-contained in one source file.
