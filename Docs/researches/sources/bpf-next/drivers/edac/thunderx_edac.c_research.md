# Research: sources/bpf-next/drivers/edac/thunderx_edac.c

Source group: `group-001283-0c6df3c9a6c0`
Grouped report: `Docs/researches/groups/group-001283-0c6df3c9a6c0_research.md`

## `sources/bpf-next/drivers/edac/thunderx_edac.c`
- Purpose: multi-function EDAC module for Cavium ThunderX covering memory controllers (`LMC`), OCX interconnect, and L2 cache blocks (`TAD/CBC/MCI`) with MSI-X interrupts and optional debugfs-based fault injection.
- Important symbols/config: repeated error decoding pattern uses `struct error_descr` plus `decode_register()`. Major probe/remove pairs are `thunderx_lmc_probe/remove`, `thunderx_ocx_probe/remove`, and `thunderx_l2c_probe/remove`; module init registers all three PCI drivers. LMC address reconstruction is in `thunderx_faddr_to_phys()`.
- Dependencies/integration: PCI + MSI-X heavy; EDAC core uses both `mem_ctl_info` and `edac_device_ctl_info` depending on block type. Debug/test paths rely on debugfs, `stop_machine()`, explicit cache maintenance instructions, and ThunderX-specific system instructions.
- Risks: ring-buffered ISR/threaded-ISR handoff is lockless and assumes bounded interrupt volume; address reconstruction depends on several topology bits (`xbits`, bank XOR, L2 aliasing) read from hardware and can be wrong if layout assumptions drift. Debug injection is invasive and architecture-specific.
- Study notes: treat this as three drivers in one file. LMC is the closest to classic memory EDAC; OCX/L2C use EDAC device reporting for interconnect/cache ECC and protocol faults rather than DIMM-oriented reporting.
