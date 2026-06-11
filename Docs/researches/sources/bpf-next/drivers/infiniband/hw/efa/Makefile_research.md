# Research: sources/bpf-next/drivers/infiniband/hw/efa/Makefile

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/Makefile`
- Purpose: selects the EFA object list when `CONFIG_INFINIBAND_EFA` is enabled.
- Key symbols/configuration: `obj-$(CONFIG_INFINIBAND_EFA) += efa.o`; aggregate objects `efa_com_cmd.o efa_com.o efa_main.o efa_verbs.o`.
- Dependencies/integration: shows the communication layer (`efa_com*`) and verbs/device layer (`efa_main`, `efa_verbs`) are linked into one module.
- Risks/study notes: useful roadmap for reading order; the ABI/transport files in this prompt are only part of the whole driver.
