# Research: sources/bpf-next/drivers/net/can/cc770/Makefile

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/cc770/Makefile`
- Purpose: build manifest for the CC770 CAN driver family.
- Important symbols/configuration: `obj-$(CONFIG_CAN_CC770) += cc770.o` for shared core, with `cc770_isa.o` and `cc770_platform.o` behind the corresponding frontend configs.
- Dependencies: mirrors the Kconfig structure for CC770.
- Integration role: shows the same “shared core plus bus wrappers” pattern used elsewhere in `drivers/net/can/`.
- Risks: no runtime logic; useful mainly for source navigation and symbol origin tracing.
- Study notes: if researching CC770 further, this file says the entry points of interest are the core `cc770.o` and two transport-specific wrappers.
