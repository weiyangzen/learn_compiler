# Research: sources/bpf-next/include/linux/ssb/ssb_driver_pci.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/ssb/ssb_driver_pci.h`
- Purpose / key symbols / deps: SSB PCI core register map and PCI-core helper API. Defines control/arbiter/interrupt/mailbox/GPIO/SB-to-PCI translation/SPROM offsets, boardflags, `struct ssb_pcicore`, and setup/IRQ-routing helpers behind `CONFIG_SSB_DRIVER_PCICORE`.
- Integration / risks / study notes: this is another hardware ABI map; driver code uses it to configure host/cardbus modes and interrupt vectors. Risks are revision-dependent register availability and translation mode bitfields that directly affect DMA and config-space access.
