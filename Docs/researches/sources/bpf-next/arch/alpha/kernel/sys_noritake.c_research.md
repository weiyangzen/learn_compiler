# Research: sources/bpf-next/arch/alpha/kernel/sys_noritake.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_noritake.c`
- Noritake/Corelle/Alcor-Primo support: two-level custom IRQ summary handling, SRM vector correction, and PCI routing across a built-in bridge.
- Important symbols: `noritake_irq_type`, `noritake_device_interrupt`, `noritake_srm_device_interrupt`, `noritake_init_irq`, `noritake_map_irq`, `noritake_swizzle`, vector `noritake_primo_mv`.
- Dependencies/integration: uses CIA init, PIC/DMA helpers, direct I/O summary/mask ports `0x54a/0x54c`, and common PCI swizzle for non-built-in bridges.
- Risks/study notes: SRM interrupt numbering again needs manual adjustment (`irq + 1` for PCI space); map tables mix primary-bus and behind-the-built-in-bridge slots in one linear IDSEL space; 48 IRQs are exposed but only a subset are wired.
