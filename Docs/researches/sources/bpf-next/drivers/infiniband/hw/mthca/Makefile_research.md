# Research: sources/bpf-next/drivers/infiniband/hw/mthca/Makefile

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/Makefile`
- Purpose: build recipe for the `ib_mthca` module.
- Important symbols/configuration: `obj-$(CONFIG_INFINIBAND_MTHCA) += ib_mthca.o`; object list enumerates core subsystems such as command handling, EQ/CQ/QP/MR/PD/SRQ, provider glue, UARs, and catastrophic error handling.
- Dependencies: the file set named in `ib_mthca-y`.
- Integration role: reveals the driver’s decomposition and link order at build time.
- Risks: none in logic; useful as a subsystem inventory for navigation.
- Study notes: `mthca_memfree.o` and `mthca_reset.o` indicate explicit support for both classic and MemFree-era device modes plus restart handling.
