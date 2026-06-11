# Research: sources/bpf-next/drivers/pinctrl/pinctrl-amdisp.h

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-amdisp.h`
Purpose: static pin/group/function metadata for the AMDISP driver.

Important symbols/configuration:
- `amdisp_pins[]`: three pins named `GPIO_0`..`GPIO_2`.
- `amdisp_range_pins[]` and `amdisp_range_pins_name[]`: GPIO-visible range numbering/names.
- `enum amdisp_functions` and `amdisp_functions[]`: only one exported function, `gpio`.
- `struct amdisp_function` and `struct amdisp_pingroup`: local metadata types.
- `amdisp_groups[]`: three one-pin groups, each with `offset = id`.

Dependencies/integration:
- Consumed directly by `pinctrl-amdisp.c` to populate the runtime `amdisp_pinctrl_data`.
- Uses local macros `AMDISP_GPIO_PINS`, `FUNCTION`, and `PINGROUP` to keep the tables compact.

Risks:
- `struct amdisp_pingroup.funcs` is declared `unsigned int *` but `PINGROUP` initializes it with `(int[]){ ... }`; the types are compatible enough for C compilation but not especially clean.
- The header models pinmux concepts that the `.c` file currently does not expose through `pmxops`.

Study notes:
- The header is intentionally tiny; it describes a fixed three-pin block with one logical function.
- Group names `gpio0`..`gpio2` are what the gpiochip range and pinctrl groups line up on.
