# Research: sources/bpf-next/drivers/comedi/drivers/adl_pci7250.c

Source group: `group-001200-ce7a3177c5a4`
Grouped report: `Docs/researches/groups/group-001200-ce7a3177c5a4_research.md`

## `sources/bpf-next/drivers/comedi/drivers/adl_pci7250.c`
- Purpose: driver for PCI-7250/LPCI-7250/LPCIe-7250 relay output and isolated DI boards, supporting both I/O-port and MMIO register access.
- Key symbols: bus-width abstraction `adl_pci7250_read8()/write8()`, DO/DI `insn_bits`, subsystem-ID-based channel sizing in `pci7250_auto_attach()`.
- Dependencies: COMEDI PCI core; conditional `CONFIG_HAS_IOPORT` support; BAR2 must expose at least 8 bytes.
- Integration role: auto-detects whether board is newer MMIO LPCIe variant or older port-I/O variant, then exposes one DO and one DI subdevice with either 8 or 32 channels depending on subsystem device ID.
- Risks: 32-channel assumption for older boards is deliberate and may exceed actual fitted hardware if optional expansion modules are absent, though comments say it should fail harmlessly.
