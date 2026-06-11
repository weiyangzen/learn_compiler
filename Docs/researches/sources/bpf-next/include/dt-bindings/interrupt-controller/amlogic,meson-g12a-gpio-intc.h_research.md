# Research: sources/bpf-next/include/dt-bindings/interrupt-controller/amlogic,meson-g12a-gpio-intc.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/interrupt-controller/amlogic,meson-g12a-gpio-intc.h`
Purpose: maps Meson G12A GPIO interrupt-controller IRQ IDs to GPIO bank pins. Important symbols are contiguous `IRQID_*` constants with comments documenting bank-to-range mapping (`GPIOAO`, `GPIOZ`, `GPIOH`, `BOOT`, `GPIOC`, `GPIOA`, `GPIOX`, `GPIOE`). No includes; consumed by GPIO interrupt DT nodes/drivers. Risks/study notes: bank widths are non-uniform, so the comments are part of the effective ABI documentation and off-by-one mistakes are easy.
