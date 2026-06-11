# Research: sources/bpf-next/drivers/peci/Makefile

Source group: `group-002966-6efa95c1ddca`
Grouped report: `Docs/researches/groups/group-002966-6efa95c1ddca_research.md`

## `sources/bpf-next/drivers/peci/Makefile`
Build glue for the PECI subsystem. It links `peci.o` from `core.o request.o device.o sysfs.o`, builds `peci-cpu.o` from `cpu.o`, and descends into `controller/` unconditionally with controller object selection handled there. Study note: this layout shows a clean split between bus core, CPU-facing auxiliary-device producer, and hardware adapters.
