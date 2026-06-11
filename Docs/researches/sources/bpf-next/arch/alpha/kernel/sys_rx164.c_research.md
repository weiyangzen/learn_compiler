# Research: sources/bpf-next/arch/alpha/kernel/sys_rx164.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_rx164.c`
- RX164 support for Polaris-based systems, with direct config-space IRQ mask access and a board-revision-sensitive PCI routing table.
- Important symbols: `rx164_irq_type`, `rx164_device_interrupt`, `rx164_init_irq`, `rx164_map_irq`, vector `rx164_mv`; mask/summary registers at dense-config offsets `0x74` and `0x84`.
- Dependencies/integration: uses Polaris core init, ISA no-IACK cascade helper `isa_no_iack_sc_device_interrupt`, common PCI swizzle, and generic PCI init.
- Risks/study notes: comments document different pass1/pass2 hardware routing, but live code uses only the pass2-style table and explicitly says revision detection is missing; interrupt 20 is reserved as ISA cascade; no reboot hook is provided.
