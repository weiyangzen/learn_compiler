# Research: sources/bpf-next/arch/powerpc/platforms/44x/fsp2.c

Source group: `group-000840-92a27ab16c79`
Grouped report: `Docs/researches/groups/group-000840-92a27ab16c79_research.md`

## `sources/bpf-next/arch/powerpc/platforms/44x/fsp2.c`
Purpose: FSP-2 board support with aggressive machine-check/error-interrupt diagnostics, low-level DCR/L2/CMU setup, and platform bring-up.
Key symbols/config: IRQ-compatible strings (`FSP2_*`), diagnostic dump helpers (`l2regs()`, `show_plbopb_regs()`), multiple fatal IRQ handlers, `critical_irq_setup()`, `fsp2_probe()`, `fsp2_irq_init()`.
Dependencies/integration: depends on dense DCR/L2/CMU register definitions from `fsp2.h`, OF IRQ mapping, UIC, and machine descriptor wiring.
Risks/study notes: most handlers `panic()` after logging; bring-up code toggles numerous SoC-specific error masks and workarounds, so this file is strongly tied to exact silicon/documentation.
