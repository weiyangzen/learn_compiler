# Research: sources/bpf-next/drivers/net/fddi/skfp/Makefile

Source group: `group-002677-130f9b68627c`
Grouped report: `Docs/researches/groups/group-002677-130f9b68627c_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/Makefile`
- Purpose: Kbuild manifest for the SysKonnect FDDI PCI driver subset, assembling `skfp.o` from many implementation objects.
- Important symbols/config: `obj-$(CONFIG_SKFP) += skfp.o`, the `skfp-objs` list, and `ccflags-y := -DPCI -DMEM_MAPPED_IO -Wno-strict-prototypes`.
- Dependencies: the build depends on `CONFIG_SKFP` and on the listed translation units (`skfddi.o`, `hwmtm.o`, `fplustm.o`, `smt.o`, `cfm.o`, `ecm.o`, `pcmplc.o`, `pmf.o`, `queue.o`, `rmt.o`, `smtdef.o`, `smtinit.o`, `smttimer.o`, `srf.o`, `hwt.o`, `drvfbi.o`, `ess.o`).
- Integration role: this file is the only visible composition point for the `skfp` driver and shows that Linux-specific build settings are layered on top of a larger shared codebase.
- Risks: the note explicitly says warnings are tolerated to preserve source sharing across projects, and `-Wno-strict-prototypes` suppresses at least one class of diagnostics, so build cleanliness is knowingly traded off against portability/common-source maintenance.
- Study notes: use this file as the module map for the `skfp` subtree; the object list suggests a split between hardware-management code, SMT protocol/state machines, timers, and Linux glue.
