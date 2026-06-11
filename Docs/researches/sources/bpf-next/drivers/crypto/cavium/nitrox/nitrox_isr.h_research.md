# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_isr.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_isr.h`
- Purpose: interrupt/SR-IOV interface header for NITROX.
- Important symbols/config: PF and SR-IOV interrupt registration prototypes plus conditional `nitrox_sriov_configure()` stub under `CONFIG_PCI_IOV`.
- Integration/study notes: small header, but it defines the call boundary between main device lifecycle code and interrupt/SR-IOV support.
