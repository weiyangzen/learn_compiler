# Research: sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa2xx.h

Source group: `group-003024-102d1a96f76c`
Grouped report: `Docs/researches/groups/group-003024-102d1a96f76c_research.md`

## `sources/bpf-next/drivers/pinctrl/pxa/pinctrl-pxa2xx.h`
- Purpose: shared PXA2xx data structures and macros for declarative pin/function tables.
- Important symbols: `PXA_FUNCTION`, `PXA_PIN`, `PXA_GPIO_PIN`, `PXA_GPIO_ONLY_PIN`, `PXA_PINCTRL_PIN`; structs `pxa_desc_function`, `pxa_desc_pin`, `pxa_pinctrl`; exported init entrypoint `pxa2xx_pinctrl_init()`.
- Configuration/data model: alternate-function entries carry a string name and packed `muxval`; GPIO-capable pins implicitly prepend `"gpio_in"` and `"gpio_out"` pseudo-functions.
- Dependencies: expects Linux pinctrl core types like `struct pingroup` and `struct pinfunction`.
- Integration role: defines the ABI between family table files and the common engine.
- Risks: the init prototype names the sleep register array parameter `base_gpsr[]`, while the implementation uses `base_pgsr[]`; harmless at C level but signals naming drift. Macros build compound literals for function arrays, so storage lifetime depends on static initialization contexts.
- Study notes: the header makes clear that PXA support is pin-centric, not multi-pin-group-centric.
