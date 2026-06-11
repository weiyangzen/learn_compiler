# Research: sources/bpf-next/arch/alpha/kernel/sys_sable.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_sable.c`
- Shared Sable/Lynx interrupt-swizzle infrastructure plus Sable-Gamma machine vector; translates between Linux IRQ numbers and nonstandard hardware mask bits/ack sequences.
- Important symbols: `irq_swizzle_t`, `sable_irq_swizzle`, `sable_lynx_irq_swizzle`, `sable_lynx_*` enable/disable/ack helpers, `sable_lynx_srm_device_interrupt`, `sable_map_irq`, vector `sable_gamma_mv`.
- Dependencies/integration: built on T2 core init, custom pseudo-PIC ports `0x534..0x53d`, common ISA DMA, and common PCI swizzle.
- Risks/study notes: Linux IRQ numbers are not hardware bit numbers; the `irq_to_mask` and `mask_to_irq` tables are the real ABI glue and worth studying first; SRM vectors correspond to mask bits, not Linux legacy IRQs, so the reverse table is essential.
