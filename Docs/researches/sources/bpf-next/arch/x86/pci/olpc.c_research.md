# Research: sources/bpf-next/arch/x86/pci/olpc.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/olpc.c`
- Purpose: software-emulated PCI config space for OLPC XO-1/Geode systems that intentionally avoid AMD VSA SMM-based PCI virtualization for several on-chip devices.
- Important symbols: static fake config-header tables (`lxnb_hdr`, `gxfb_hdr`, `isa_hdr`, etc.), `is_simulated()`, `hdr_addr()`, `pci_olpc_read()` / `_write()`, and `pci_olpc_init()`.
- Dependencies/config: falls back to direct conf1 for non-simulated devices, depends on Geode detection `is_geode_lx()`, and uses a small state machine (`bar_probing`) to emulate BAR sizing.
- Integration role: installs a raw PCI backend that makes selected northbridge/southbridge functions appear PCI-like enough for the generic PCI core and drivers.
- Risks/study notes: BAR probing emulation assumes the next access after writing `~0` is a read of the same BAR; that is fine for normal sizing logic but brittle by design. Writes are mostly discarded, so this backend is closer to a controlled illusion than real config space.
