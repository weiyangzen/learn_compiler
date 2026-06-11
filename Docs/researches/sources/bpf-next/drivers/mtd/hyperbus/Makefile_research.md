# Research: sources/bpf-next/drivers/mtd/hyperbus/Makefile

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/hyperbus/Makefile`
- Purpose: Build wiring for the HyperBus subsystem.
- Important symbols/configuration: `hyperbus-core.o` under `CONFIG_MTD_HYPERBUS`; controller backends `hbmc-am654.o` and `rpc-if.o` keyed to their respective configs.
- Dependencies: Kconfig symbols from the adjacent `Kconfig`.
- Integration role: Splits framework vs controller implementation cleanly at link time.
- Risks/study notes: build graph is straightforward; controller objects do not imply the core directly here, so Kconfig coupling matters.
