# Research: sources/bpf-next/drivers/irqchip/irq-atmel-aic-common.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-atmel-aic-common.c`
- Purpose: shared support code for legacy AT91 AIC and newer AIC5 drivers: type/priority encoding, OF translation, external-IRQ tagging, and RTC/RTT fixups.
- Important symbols: `aic_chip_data.ext_irqs` marks which lines permit low/falling triggers; `aic_common_set_type()` maps Linux trigger types onto `AT91_AIC_SRCTYPE_*`; `aic_common_set_priority()` edits SMR priority bits.
- Domain/config path: `aic_common_of_init()` maps controller registers, allocates one generic chip per 32 IRQs, initializes common chip hooks (`irq_eoi`, `irq_set_wake`, `irq_shutdown`), then tags external IRQs from `atmel,external-irqs`.
- Platform fixups: `aic_common_rtc_irq_fixup()` and `aic_common_rtt_irq_fixup()` proactively disable legacy RTC/RTT interrupt sources found in DT, driven by `of_machine_get_match_data()` through `aic_common_irq_fixup()`.
- Dependencies: generic-chip irqdomain framework, OF helpers, and the private header. `kzalloc_objs()` allocates one `aic_chip_data` per chip block.
- Risks/study notes: low/falling trigger support is explicitly rejected on non-external lines; fixups silently do nothing if compatible nodes or mappings are missing; callers must still populate controller-specific registers and handlers.
