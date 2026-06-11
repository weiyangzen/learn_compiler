# Research: sources/bpf-next/arch/powerpc/include/asm/parport.h

Source group: `group-000814-46ed0777147e`
Grouped report: `Docs/researches/groups/group-000814-46ed0777147e_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/parport.h`
- Purpose: PowerPC-specific helper for probing non-PCI PC-style parallel ports from device tree.
- Important symbols/config: `parport_pc_find_nonpci_ports()` scans `pnpPNP,400` nodes, parses `reg`, maps IRQ, and calls `parport_pc_probe_port`.
- Dependencies/integration: this header is only for `drivers/parport/parport_pc.c`; it depends on OF IRQ/property APIs and the parport core probe function.
- Risks/study notes: it assumes a specific `reg` layout (`prop[1]`, `prop[2]`) and ignores malformed/oversized properties; only DT-described ports are considered.
