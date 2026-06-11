# Research: sources/bpf-next/drivers/infiniband/ulp/iser/Makefile

Source group: `group-002011-bfe2c88514bb`
Grouped report: `Docs/researches/groups/group-002011-bfe2c88514bb_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/iser/Makefile`
- Purpose: build recipe for the iSER module.
- Important symbols/configuration: `obj-$(CONFIG_INFINIBAND_ISER) += ib_iser.o`; the composite object is built from `iser_verbs.o`, `iser_initiator.o`, `iser_memory.o`, and `iscsi_iser.o`.
- Integration role: ties the Kconfig symbol to the final `ib_iser` module and reveals the implementation split across verbs, initiator, memory, and iSCSI-facing source files.
- Risks/study notes: useful as a map of subcomponents, but no runtime logic is visible here.
