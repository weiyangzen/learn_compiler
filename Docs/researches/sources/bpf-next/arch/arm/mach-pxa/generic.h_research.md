# Research: sources/bpf-next/arch/arm/mach-pxa/generic.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/generic.h`
Purpose: common prototypes and convenience macros for mach-pxa. Key symbols/config: mapping/timer prototypes, `ARRAY_AND_SIZE`, IRQ handler aliases (`pxa25x_handle_irq`, etc.), restart/reset declarations, and syscore externs. Dependencies/integration: included broadly across PXA SoC and board files to hide family differences. Risks/study notes: the `pxa2xx_clear_reset_status()` inline stub disappears on non-PXA2xx builds, so callers rely on preprocessor family selection.
