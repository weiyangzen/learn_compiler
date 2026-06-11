# Research: sources/bpf-next/drivers/net/wan/pci200syn.c

Source group: `group-002718-08ad87ae22e5`
Grouped report: `Docs/researches/groups/group-002718-08ad87ae22e5_research.md`

## `sources/bpf-next/drivers/net/wan/pci200syn.c`
- Purpose: PCI driver for Goramo PCI200SYN dual-port synchronous serial cards, also based on the HD64572 SCA-II.
- Important symbols/config: `pci200_set_iface()` selects clock routing; `pci200_pci_init_one()` validates BAR sizes, resets the PLX9052, sizes RAM, allocates IRQ, initializes both ports, and flushes SCA writes with `sca_flush()`.
- Dependencies: generic HDLC core, PCI APIs, `hd64572.h`/`hd64572.c`, PLX9052 bridge registers.
- Integration role: same pattern as PC300 but fixed to V.35/sync-serial interface semantics and a different PLX board wrapper.
- Risks/study notes: write posting is explicitly worked around with the custom `memcpy_toio` wrapper and `sca_flush()`. Resource sizing assumes a dual-port card. Again, protocol support beyond board setup is largely delegated to the shared SCA implementation.
