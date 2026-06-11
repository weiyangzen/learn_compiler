# Research: sources/bpf-next/include/linux/ssb/ssb_driver_gige.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/ssb/ssb_driver_gige.h`
- Purpose / key symbols / deps: SSB Gigabit Ethernet shim definitions. Declares register offsets/flags, `struct ssb_gige`, detection helpers from `pci_dev`, board/chip capability helpers, MAC/PHY address accessors, and init/IRQ mapping hooks under `CONFIG_SSB_DRIVER_GIGE`.
- Integration / risks / study notes: it bridges an SSB core into PCI-oriented Ethernet logic using embedded `pci_ops`/resources. Risks are strong dependence on boardflags/SPROM contents, hard-coded chip quirks (`0x4785` cases), and non-unloadable design noted in comments.
