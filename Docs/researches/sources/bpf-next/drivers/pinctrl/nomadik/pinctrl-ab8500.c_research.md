# Research: sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-ab8500.c

Source group: `group-003013-eeaf4aa4ebee`
Grouped report: `Docs/researches/groups/group-003013-eeaf4aa4ebee_research.md`

## `sources/bpf-next/drivers/pinctrl/nomadik/pinctrl-ab8500.c`
- Purpose: AB8500-specific data tables for the common ABx500 pinctrl/GPIO driver: pin descriptions, groups, functions, alternate-function encoding, GPIO ranges, and IRQ-capable GPIO clusters.
- Important symbols: pin constants `AB8500_PIN_*`, `ab8500_pins[]`, `ab8500_pinranges[]`, large group/function tables, `ab8500_alternate_functions[]`, `ab8500_gpio_irq_cluster[]`, and exported initializer `abx500_pinctrl_ab8500_init()`.
- Dependencies/config: includes AB8500 interrupt definitions from `<linux/mfd/abx500/ab8500.h>` and ABx500 framework macros/types from `pinctrl-abx500.h`.
- Integration role: pure data provider; `pinctrl-abx500.c` calls `abx500_pinctrl_ab8500_init()` to obtain the `ab8500_soc` descriptor at probe time.
- Risks: correctness is entirely table-driven, so duplicated/mistyped group names or wrong `ALTERNATE_FUNCTIONS()` bit metadata will misconfigure hardware without much runtime validation; GPIO numbering has explicit holes, so range edits must preserve the sparse numbering model.
- Study notes: group names encode both function family and mux column, e.g. `_d_1`, `_a_1`; the alternate-function comments are important for understanding why “default” may mean either `GPIOSEL=0` or `GPIOSEL=1`.
