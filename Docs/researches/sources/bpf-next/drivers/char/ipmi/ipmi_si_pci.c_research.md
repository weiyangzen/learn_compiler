# Research: sources/bpf-next/drivers/char/ipmi/ipmi_si_pci.c

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_si_pci.c`
- Purpose: PCI enumeration path for SI-class IPMI devices.
- Important symbols: module param `trypci`; `ipmi_pci_probe_regspacing()` probes KCS register spacing by temporarily setting up I/O, writing an invalid command, and checking whether status reads back nonzero.
- Probe flow: `ipmi_pci_probe()` rejects blacklist matches, maps PCI class to `ipmi_{smic,kcs,bt}_si_info`, enables the device via `pcim_enable_device()`, chooses `ipmi_si_port_setup` vs `ipmi_si_mem_setup` from BAR0 flags, sets IRQ info, logs configuration, then calls `ipmi_si_add_smi()`.
- Dependencies/integration: depends on PCI core and the generic SI port/mem setup helpers; exports init/shutdown wrappers around `pci_register_driver()`.
- Risks/study notes: unknown PCI class returns `-ENOMEM`, which looks semantically odd. Regspacing probing actively writes hardware and assumes nonzero status indicates the correct spacing.
