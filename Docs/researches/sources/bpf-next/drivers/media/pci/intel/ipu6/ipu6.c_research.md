# Research: sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6.c

Source group: `group-002166-ee7817d796ea`
Grouped report: `Docs/researches/groups/group-002166-ee7817d796ea_research.md`

## `sources/bpf-next/drivers/media/pci/intel/ipu6/ipu6.c`
- Purpose: top-level PCI driver that identifies IPU6 variants, loads firmware, initializes buttress/MMUs, creates ISYS and PSYS auxiliary devices, and handles PCI/system PM and reset.
- Key symbols/config: `isys_ipdata` and `psys_ipdata` are the built-in platform-data templates, including MMU stream-block layouts; `ipu6_internal_pdata_init()` patches those templates per hardware generation; `ipu6_pci_probe()` sequences BAR mapping, DMA mask setup, MSI policy, buttress init, firmware validation, aux-device creation, PSYS MMU bring-up, firmware authentication, and runtime PM handoff.
- Dependencies/integration/risks: anchors the entire driver stack and passes ABI-critical hardware topology to child drivers; global static platform-data structs are mutated at probe time, so assumptions about immutability or multi-device concurrency would need scrutiny; cleanup paths are layered and easy to get wrong because resources are split across devm, manual MMU teardown, aux-bus devices, firmware mappings, and PM state.
