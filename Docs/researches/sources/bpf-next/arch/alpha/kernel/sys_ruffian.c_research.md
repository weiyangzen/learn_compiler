# Research: sources/bpf-next/arch/alpha/kernel/sys_ruffian.c

Source group: `group-000679-ca5b02064dc2`
Grouped report: `Docs/researches/groups/group-000679-ca5b02064dc2_research.md`

## `sources/bpf-next/arch/alpha/kernel/sys_ruffian.c`
- Ruffian platform implementation: custom PIC initialization, PIT-based timer/RTC replacement, PCI routing across a built-in bridge, and optional MILO-only RAM probing helpers.
- Important symbols: `ruffian_init_irq`, `ruffian_init_rtc`, `ruffian_map_irq`, `ruffian_swizzle`, vector `ruffian_mv`; conditional `ruffian_get_bank_size` under `BUILDING_FOR_MILO`.
- Dependencies/integration: uses Pyxis interrupt configuration, i8259 manual programming, `rtc_timer_interrupt` on IRQ0, CIA PCI init, and common ISA DMA helpers.
- Risks/study notes: unlike most Alpha boards here, timer interrupts come from PIT IRQ0 rather than RTC; interrupt mask setup excludes several platform-specific lines as “bogus”; built-in-bridge swizzle offsets child slots by `+10`, which is easy to miss.
