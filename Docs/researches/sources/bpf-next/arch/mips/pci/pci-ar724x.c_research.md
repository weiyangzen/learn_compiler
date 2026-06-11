# Research: sources/bpf-next/arch/mips/pci/pci-ar724x.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/pci-ar724x.c`
- Purpose: AR724X PCIe root-complex driver for a single downstream device.
- Key symbols/config: `ar724x_pci_controller` tracks link state and an AR7240-specific BAR0 workaround cache. Reads/writes only allow `devfn == 0`. `ar724x_pci_hw_init()` sequences PLL/reset/LTSSM bring-up and waits for link-up.
- Dependencies/integration: uses ATH79 reset/PLL helpers, platform resources (`ctrl_base`, `cfg_base`, `crp_base`), and chained interrupt setup.
- Risks/study notes: the BAR0 cache/WAR on AR7240 is the main subtlety: software returns the desired BAR value while hardware is programmed with a magic constant. Entire driver assumes a single endpoint.
