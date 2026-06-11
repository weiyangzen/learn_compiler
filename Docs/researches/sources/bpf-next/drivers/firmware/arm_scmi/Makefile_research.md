# Research: sources/bpf-next/drivers/firmware/arm_scmi/Makefile

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/Makefile`
- Purpose: build manifest for SCMI bus/core, protocol modules, transports, quirks, and power-control driver.
- Important symbols/config: `scmi-core.o` from `bus.o`; `scmi-module.o` aggregates `driver.o`, `notify.o`, optional `quirks.o`, optional `raw_mode.o`, transport helpers, and protocol implementations including `base.o`, `clock.o`, `perf.o`, `power.o`, etc.
- Dependencies/integration: split mirrors SCMI architecture: bus/core separate from protocol implementations; recurses into `transports/` and `vendors/imx/`.
- Risks: protocol list here is the practical surface area compiled into `scmi-module.o`; symbol reachability depends on both top-level `CONFIG_ARM_SCMI_PROTOCOL` and per-file internal registration macros.
- Study notes: for this subset, `base.o` and `clock.o` are active protocol implementations; other listed protocol files are outside the prompt and should not be inferred.
