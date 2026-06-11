# Research: sources/bpf-next/drivers/irqchip/irq-atmel-aic5.c

Source group: `group-002057-04eee9778431`
Grouped report: `Docs/researches/groups/group-002057-04eee9778431_research.md`

## `sources/bpf-next/drivers/irqchip/irq-atmel-aic5.c`
- Purpose: driver for the newer AT91 AIC5 controller, supporting up to 128 IRQs with a selector-based register interface.
- Important symbols: `AT91_AIC5_SSR` selects the target interrupt before reading/writing `SMR`, `SVR`, enable/disable, clear, etc.; singleton `aic5_domain`; optional global `smr_cache` for PM restore.
- Core flow: `aic5_handle()` reads `IVR`/`ISR`, EOIs spurious cases, otherwise dispatches one IRQ. Mask/unmask/retrigger/set_type all first program `SSR` because AIC5 multiplexes per-IRQ registers through a selector.
- Domain/config: `aic5_irq_domain_xlate()` uses common 3-cell parsing and writes the DT priority into `AT91_AIC5_SMR`. `aic5_of_init()` parameterizes instance size by SoC-specific `nirqs`.
- PM behavior: suspend/resume optionally save every `SMR`, then replay `SPU/SVR/SMR` and enabled-state on resume. Shutdown disables and clears every interrupt per chip block.
- Integration: per-compatible init wrappers set fixed IRQ counts (`77`, `48`, `68`, `50`, `70`) and register through `IRQCHIP_DECLARE`. SoC fixup tables reuse RTC/RTT fixups from the common file.
- Risks/study notes: the controller shares registers across 32-IRQ generic-chip slices, so all operations lock the first chip’s spinlock; `smr_cache` is only allocated for `sama5d2`, so resume has two different restore paths.
