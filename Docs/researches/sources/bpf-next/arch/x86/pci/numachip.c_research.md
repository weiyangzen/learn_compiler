# Research: sources/bpf-next/arch/x86/pci/numachip.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/numachip.c`
- Purpose: NumaConnect-specific MMCONFIG accessor variant that protects AMD northbridge bus-0 decoding during remote I/O.
- Important symbols: `limit`, `pci_mmcfg_read_numachip()` / `_write_numachip()`, `pci_mmcfg_numachip`, and `pci_numachip_init()`.
- Dependencies/config: reuses MMCONFIG region lookup and virtual bases, plus raw PCI access to read HyperTransport fabric sizing from AMD NB config register `0x60`.
- Integration role: swaps both `raw_pci_ops` and `raw_pci_ext_ops` to a guarded MMCONFIG backend after computing the highest valid AMD northbridge devfn.
- Risks/study notes: accesses at `bus == 0` and `devfn >= limit` are deliberately suppressed, returning all-ones on reads. That changes enumeration semantics and is easy to miss if debugging absent devices on Numascale hardware.
