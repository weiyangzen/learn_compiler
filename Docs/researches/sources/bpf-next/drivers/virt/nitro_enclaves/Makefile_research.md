# Research: sources/bpf-next/drivers/virt/nitro_enclaves/Makefile

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/nitro_enclaves/Makefile`
- Purpose: builds Nitro Enclaves driver from `ne_pci_dev.o` and `ne_misc_dev.o`.
- Integration role: clear split between PCI transport/device control and miscdevice/userspace enclave lifecycle logic.
- Study notes: KUnit test source is included from `ne_misc_dev.c`, not as a separate object.
