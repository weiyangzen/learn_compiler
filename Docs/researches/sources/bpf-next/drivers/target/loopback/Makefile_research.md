# Research: sources/bpf-next/drivers/target/loopback/Makefile

Source group: `group-003355-13f4bb86cae7`
Grouped report: `Docs/researches/groups/group-003355-13f4bb86cae7_research.md`

## `sources/bpf-next/drivers/target/loopback/Makefile`
- Purpose: build rule for the loopback fabric.
- Important symbols/config: `obj-$(CONFIG_LOOPBACK_TARGET) += tcm_loop.o`.
- Dependencies/integration/risk/study: single-object module; no special flags or split objects, so all loopback functionality is compiled from `tcm_loop.c`.
