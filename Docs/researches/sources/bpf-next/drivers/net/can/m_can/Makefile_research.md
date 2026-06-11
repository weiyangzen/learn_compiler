# Research: sources/bpf-next/drivers/net/can/m_can/Makefile

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/m_can/Makefile`
Purpose: object composition for the M_CAN family. Key mapping: `m_can.o` is the shared core, `m_can_pci.o` and `m_can_platform.o` are glue layers, and `tcan4x5x.o` is a composite of `tcan4x5x-core.o` plus `tcan4x5x-regmap.o`. Integration role: confirms the architecture split visible in source. Study note: read the core before the transport files, since they mostly implement `m_can_ops`.
