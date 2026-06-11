# Research: sources/bpf-next/include/linux/mfd/wm8994/gpio.h

Source group: `group-003783-1e546778dc47`
Grouped report: `Docs/researches/groups/group-003783-1e546778dc47_research.md`

## `sources/bpf-next/include/linux/mfd/wm8994/gpio.h`
Purpose: WM8994-family GPIO configuration definitions, covering alternate-function selection and per-pin control bits.

Important symbols/configuration: `WM8994_GPIO_MAX` and function IDs `WM8994_GP_FN_*` enumerate pin mux roles such as GPIO, IRQ, mic detect, FLL lock, DRC activity, and clock outputs. `WM8994_GPN_*` masks define direction, pulls, polarity, output config, debounce, level, and function fields for a GPIO register.

Dependencies: none beyond standard preprocessing.

Integration role: child GPIO or board-setup code uses these symbolic values to build GPIO register contents for WM8994 pins.

Risks: function constants are pin-capability-agnostic in this header; `WM8994_GP_FN_PIN_SPECIFIC` hints not every function is valid on every pin, but no validation table is present here. Raw bit composition is left to callers.

Study notes: the register model is compact: one function field plus generic electrical controls. Pair this with platform data GPIO defaults from `pdata.h`.
