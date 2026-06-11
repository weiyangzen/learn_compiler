# Research: sources/bpf-next/drivers/comedi/drivers/ii_pci20kc.c

Source group: `group-001205-6c7c55629332`
Grouped report: `Docs/researches/groups/group-001205-6c7c55629332_research.md`

## `sources/bpf-next/drivers/comedi/drivers/ii_pci20kc.c`
Legacy memory-mapped Comedi driver for Intelligent Instruments PCI-20001C carrier boards with optional plug-in AI/AO modules plus optional 32-bit DIO on the carrier. Important structure is the carrier/module address layout (`II20K_MOD_OFFSET`, module ID registers), with module-specific setup split across `ii20k_init_module()`, `ii20k_ai_setup()`, and `ii20k_dio_config()`. Integration role is dynamic subdevice construction based on carrier and module IDs; risks include manual memory-address configuration instead of PCI auto-discovery, hard-coded AI settling times per gain, no interrupt use despite module status bits, and DIO direction semantics depending on port-wide masks rather than per-bit configuration.
