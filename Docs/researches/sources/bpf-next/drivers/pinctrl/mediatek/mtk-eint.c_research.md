# Research: sources/bpf-next/drivers/pinctrl/mediatek/mtk-eint.c

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/mtk-eint.c`
- Purpose: reusable MediaTek external interrupt library that builds an IRQ domain, manages mask/wake/debounce state, and bridges pinctrl GPIOs into chained IRQ handling.
- Important symbols: generic register layout `mtk_generic_eint_regs`, exported debounce tables, IRQ chip callbacks, `mtk_eint_irq_handler`, suspend/resume helpers, `mtk_eint_set_debounce`, and `mtk_eint_do_init`.
- Dependencies/integration: depends on `mtk-eint.h`, GPIO chip IRQ locking, a host-provided `gpio_xlate` callback set, and a parent chained IRQ.
- Risks/study notes: `mtk_eint_irq_request_resources()` locks the GPIO as IRQ before `set_gpio_as_eint()` and does not visibly unwind on later failure; `pin_list[inst][index]` assumes per-instance pin indexes are dense enough for allocated array size; dual-edge support is software-emulated by flipping polarity and may be timing-sensitive.
