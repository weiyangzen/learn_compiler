# Research: sources/binutils-gdb/sim/ppc/hw_phb.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/hw_phb.c`
- Purpose: PCI Host Bridge model translating Open Firmware `ranges`/PCI unit addresses into parent-bus mappings, plus PCI-side attach, MMIO, and DMA behavior.
- Important symbols: `phb_space` describes one PCI address space map (`memory`, `I/O`, `config`, `special`); `hw_phb_init_address` parses `ranges`; `hw_phb_unit_decode` / `hw_phb_unit_encode` convert textual PCI addresses; `hw_phb_address_to_attach_address` resolves relocatable addresses via `assigned-addresses`.
- Dependencies: uses `device_table.h`, `hw_phb.h`, `corefile.h`; relies on Open Firmware properties `#address-cells = 3`, `#size-cells = 2`, and `ranges`.
- Integration role: bridge device exporting both `"phb"` and `"pci"` descriptors; parent bus accesses are mapped into child PCI core maps, while child device attachments populate those maps with `core_attach`.
- Notable behavior: only 32-bit attach addresses/sizes are supported in practice; DMA into the bridge’s own mapped PCI memory is rejected and otherwise forwarded upward to the parent bus.
- Risks/study notes: config space is intentionally not really implemented; `set_hh_hh` writes `cells[2]` instead of `cells[1]`, which looks suspicious for 64-bit address handling; many documented PCI features are left unimplemented (interrupt-ack, special cycles, aliased ranges, CHRP extras).
