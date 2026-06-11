# Research: sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa25x.c

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa25x.c`
- Purpose: PXA25x-specific pin database plus probe glue for the shared PXA2xx engine.
- Important symbols: `pxa25x_pins[]` encodes each GPIO pin’s alternate functions using `PXA_GPIO_PIN`, `PXA_GPIO_ONLY_PIN`, `PXA_FUNCTION`; `pxa25x_pinctrl_probe()` maps AF, direction, and sleep-state register windows then calls `pxa2xx_pinctrl_init()`.
- Dependencies: local `pinctrl-pxa2xx.h`, OF match `"marvell,pxa25x-pinctrl"`, shared PXA2xx core.
- Integration role: purely declarative SoC layer defining mux names and mux values expected by the generic PXA2xx implementation.
- Risks: register-base pointer arithmetic uses `sizeof(base_af[0])` / `sizeof(base_dir[0])`, i.e. pointer size, not register stride in bytes; if literal in this source, that is suspicious and likely wrong for MMIO block stepping. Function names are duplicated across pins and become global function identifiers in the shared core.
- Study notes: the function list includes implicit `"gpio_in"`/`"gpio_out"` on most pins, which the common layer later promotes into actual pinctrl functions.
