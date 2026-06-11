# Research: sources/bpf-next/drivers/ssb/pcihost_wrapper.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/ssb/pcihost_wrapper.c`
PCI-host wrapper that installs standard `probe`/`remove` hooks on an externally supplied `struct pci_driver` via exported `ssb_pcihost_register()`. `ssb_pcihost_probe()` allocates `struct ssb_bus`, enables the PCI function, requests BARs, disables RETRY_TIMEOUT in config dword `0x40`, then calls `ssb_bus_pcibus_register()`; PM sleep hooks suspend/resume the SSB bus around PCI save/disable/restore/enable. Main dependencies are Linux PCI/PM APIs plus core SSB bus helpers; study the manual config-register tweak and the wakeup-path propagation in suspend.
