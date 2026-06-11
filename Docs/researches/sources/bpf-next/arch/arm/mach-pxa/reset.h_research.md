# Research: sources/bpf-next/arch/arm/mach-pxa/reset.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/reset.h`
Purpose: exported reset-status bits and reset helper declarations. Key symbols/config: `RESET_STATUS_*`, `RESET_STATUS_ALL`, plus prototypes for `clear_reset_status()`, `pxa_register_wdt()`, and `init_gpio_reset()`. Dependencies/integration: used by SoC init and restart code to normalize reset-cause handling. Risks/study notes: the status bit meanings are abstracted from `RCSR` on PXA2xx and `ARSR` on PXA3xx via `clear_reset_status()`.
