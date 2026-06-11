# Research: sources/bpf-next/drivers/soundwire/Makefile

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/Makefile`
Purpose: maps Kconfig symbols to the SoundWire core and vendor object lists. Important symbols/configuration: `soundwire-bus-y` aggregates core bus/runtime pieces; optional `debugfs.o` and `irq.o` are gated by `CONFIG_DEBUG_FS` and `CONFIG_IRQ_DOMAIN`; vendor modules are `soundwire-amd.o`, `soundwire-cadence.o`, `soundwire-intel.o`, `soundwire-qcom.o`. Dependencies: build composition follows `CONFIG_SOUNDWIRE*` symbols from Kconfig.

Integration role: shows layering clearly: common bus/core objects, optional generic bandwidth allocation helper, and vendor-specific masters on top. Study notes: AMD is split between `amd_init.o` and `amd_manager.o`; Intel links both Cadence-based and Intel-specific files, indicating Cadence IP reuse there.
