# Research: sources/bpf-next/drivers/parisc/asp.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/asp.c`
- Purpose: driver for the ASP/Cutoff ASIC on PA-RISC, primarily setting up ASIC interrupt routing and optional LED support.
- Important symbols/config: `asp_choose_irq()` maps child `sversion` values to ASP-local IRQ lines; `asp_init_chip()` reads version, claims hardcoded `ASP_GSC_IRQ`, programs VIPER interrupt word, registers with common GSC setup, and optionally registers LED support under `CONFIG_CHASSIS_LCD_LED`.
- Dependencies: GSC core (`gsc_claim_irq`, `gsc_common_setup`, `gsc_fixup_irqs`, `gsc_asic_intr`), parisc device tree, LED API, MMIO via `gsc_readb/writel`.
- Integration role: represents one concrete GSC-style interrupt controller/bridge instance. It hands child devices stable Linux IRQs through the shared GSC infrastructure.
- Risks: child IRQ routing is table-driven by fixed `sversion` values and hardware path special cases; `ASP_INTERRUPT_ADDR` differs from firmware-reported HPA, so register-space assumptions are baked in.
- Study notes: compare with `lasi.c` and `gsc.c`; ASP is a thin front-end over the generic GSC-ASIC interrupt model.
