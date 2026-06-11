# Research: sources/bpf-next/drivers/irqchip/irq-atmel-aic.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-atmel-aic.c`
- Purpose: driver for the original 32-line AT91 AIC, built on the common Atmel AIC helpers.
- Important symbols: register offsets like `AT91_AIC_IVR`, `AT91_AIC_ISR`, `AT91_AIC_EOICR`; singleton `aic_domain`; top-level handler `aic_handle()`.
- Core flow: IRQ entry reads IVR/ISR, EOIs spurious cases, otherwise dispatches `irqnr` into the domain. `aic_hw_init()` drains EOIs, programs spurious vector, disables/clears all lines, and initializes service vectors.
- Configuration: `aic_irq_domain_xlate()` reuses common translation but also writes per-IRQ priority from the DT third cell into `AT91_AIC_SMR`. `aic_set_type()` updates sense bits in the same register.
- PM hooks: optional suspend/resume/shutdown switch between `mask_cache` and `wake_active`, using generic-chip bookkeeping.
- Integration: `aic_of_init()` calls `aic_common_of_init()`, fills generic-chip register hooks, then installs the architecture-wide IRQ entry via `set_handle_irq()`. SoC-specific fixups are selected from `aic_irq_fixups`.
- Risks/study notes: singleton `aic_domain` rejects multiple instances; DT IRQ spec must carry 3 cells because priority is consumed here; comments reference “Enable interrupt on AIC5” in `aic_retrigger()`, likely copied text rather than behavior.
