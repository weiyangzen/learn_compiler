# Research: sources/bpf-next/arch/powerpc/include/asm/immap_cpm2.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/immap_cpm2.h`
- Purpose: comprehensive internal memory-map structs for CPM2-based SoCs.
- Important symbols: dozens of packed hardware register block typedefs (`sysconf_*`, `memctl_cpm2_t`, `sit_cpm2_t`, `pci_cpm2_t`, `intctl_cpm2_t`, `iop_cpm2_t`, `fcc_t`, `scc_t`, `usb_cpm2_t`, etc.), umbrella `cpm2_map_t`, global `cpm2_immr`.
- Dependencies/integration: low-level board/platform drivers use these structs as MMIO register maps.
- Risks/study notes: this file is essentially a hardware map database. Padding arrays preserve exact offsets; accidental reformatting or field-type changes would be dangerous.
