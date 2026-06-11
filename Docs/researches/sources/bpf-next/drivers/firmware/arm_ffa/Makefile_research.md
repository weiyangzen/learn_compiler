# Research: sources/bpf-next/drivers/firmware/arm_ffa/Makefile

Source group: `group-001288-0cd2f3718059`
Grouped report: `Docs/researches/groups/group-001288-0cd2f3718059_research.md`

## `sources/bpf-next/drivers/firmware/arm_ffa/Makefile`
- Purpose: composes the FF-A stack into split objects.
- Important symbols/config: `ffa-core.o` aggregates `bus.o`; `ffa-module.o` aggregates `driver.o` plus optional `smccc.o`; both are built under `CONFIG_ARM_FFA_TRANSPORT`.
- Dependencies/integration: the split suggests the bus/core and driver/transport pieces are linked separately but enabled together.
- Risks: naming is easy to misread: `ffa-transport-$(CONFIG_ARM_FFA_SMCCC)` populates transport backend pieces, but `ffa-module-objs` currently references `$(ffa-transport-y)`, so correctness depends on Kbuild variable expansion conventions here.
- Study notes: useful for locating which files own bus registration versus firmware-call plumbing.
