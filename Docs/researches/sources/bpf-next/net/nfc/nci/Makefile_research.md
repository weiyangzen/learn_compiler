# Research: sources/bpf-next/net/nfc/nci/Makefile

Source group: `group-004119-c226849b3474`
Grouped report: `Docs/researches/groups/group-004119-c226849b3474_research.md`

## `sources/bpf-next/net/nfc/nci/Makefile`
- Purpose: object composition for the NCI subsystem.
- Important symbols: `nci-objs := core.o data.o lib.o ntf.o rsp.o hci.o`; optional `nci_spi-y := spi.o`; `nci_uart-y := uart.o`.
- Dependencies: tied directly to the Kconfig symbols in the same directory.
- Integration role: shows the static module partitioning: one core module plus optional transport modules.
- Risks: none directly; useful as the authoritative source for which compilation units comprise `nci.o`.
- Study notes: the inclusion of `hci.o` means NCI has an embedded HCI-over-NCI compatibility layer, not a separate module.
