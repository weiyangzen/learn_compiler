# Research: sources/bpf-next/drivers/pinctrl/visconti/pinctrl-common.c

Source group: `group-003069-859d64f5c301`
Grouped report: `Docs/researches/groups/group-003069-859d64f5c301_research.md`

## `sources/bpf-next/drivers/pinctrl/visconti/pinctrl-common.c`
Purpose: Shared runtime implementation for Visconti pinctrl/pinmux/pinconf drivers. This file contains the actual register programming logic; SoC files only provide metadata.

Important symbols/configuration: `struct visconti_pinctrl` stores MMIO base, pinctrl descriptors, SoC devdata, and a spinlock. `visconti_pin_config_set()` handles generic pinconf writes for bias and drive strength; pull-up/down is implemented via `pudsel` and `pude`, while drive strength accepts only 2/4/8/16/24/32 mA and encodes them into a 4-bit field using `DIV_ROUND_CLOSEST(arg, 2) - 1`. `visconti_set_mux()` writes the group’s mux register/mask/value. `visconti_gpio_request_enable()` switches a pin back to its GPIO mux definition. `visconti_pinctrl_probe()` allocates runtime pin descriptors, maps MMIO, registers pinctrl, optionally calls a SoC unlock hook, and enables the controller.

Dependencies/integration: Relies on SoC metadata from `pinctrl-common.h`, generic pinctrl core helpers, Linux IO helpers, and `devm_pinctrl_register_and_init()`. Used by `pinctrl-tmpv7700.c`.

Risks/study notes: There is no readback/verification after writes. Unsupported drive-strength values fail with `-EINVAL`; unsupported pinconf params fail with `-EOPNOTSUPP`. The GPIO request path indexes `devdata->gpio_mux[pin]` directly, so SoC tables must cover every pin. Locking is register-wide via one spinlock, which is simple but coarse.
