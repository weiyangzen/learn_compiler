# Research: sources/bpf-next/drivers/parport/Makefile

Source group: `group-002943-7a6f813ed82c`
Grouped report: `Docs/researches/groups/group-002943-7a6f813ed82c_research.md`

## `sources/bpf-next/drivers/parport/Makefile`
- Purpose: build rules for the parport subsystem.
- Important symbols/config:
  `parport-objs := share.o ieee1284.o ieee1284_ops.o procfs.o`.
  `daisy.o` and `probe.o` are only added when `CONFIG_PARPORT_1284=y`, not `m`.
  Low-level drivers are individually tied to their config symbols, including `parport_gsc.o`, `parport_amiga.o`, `parport_atari.o`, and `parport_pc.o`.
- Dependencies:
  direct mapping from Kconfig symbols to object composition.
- Integration role: expresses that IEEE 1284 core is always part of `parport.o`, while transport-specific backends are separate modules/objects.
- Risks:
  the `ifeq ($(CONFIG_PARPORT_1284),y)` condition means daisy/probe are omitted for modular `PARPORT_1284`, which is intentional but easy to overlook during config analysis.
- Study notes:
  use this together with `Kconfig` to understand which files are reachable on PA-RISC versus other architectures.
