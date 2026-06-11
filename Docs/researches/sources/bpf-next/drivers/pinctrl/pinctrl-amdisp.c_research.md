# Research: sources/bpf-next/drivers/pinctrl/pinctrl-amdisp.c

Source group: `group-003016-5fe1a47c7177`
Grouped report: `Docs/researches/groups/group-003016-5fe1a47c7177_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-amdisp.c`
Purpose: minimal AMD display/ISP pinctrl+GPIO driver exposing three output-only GPIO-style control pins.

Important symbols/configuration:
- `amdisp_pinctrl_data` bundles static tables from `pinctrl-amdisp.h`.
- `struct amdisp_pinctrl` carries the pinctrl descriptor, gpiochip, gpio range, MMIO base, and a raw spinlock.
- Pinctrl ops only expose group enumeration (`amdisp_get_groups_count/name/pins`); there is no pinmux op implementation.
- GPIO ops are output-centric: `amdisp_gpio_get_direction()` always returns output, input direction is unsupported, output direction is a no-op, and reads/writes toggle `BIT(GPIO_CONTROL_PIN)` at three fixed offsets.

Dependencies/integration:
- Uses `devm_pinctrl_register_and_init()` + `pinctrl_enable()` to publish the pin controller, then `devm_gpiochip_add_data()` and `pinctrl_add_gpio_range()` to link GPIO numbering back to pins.
- Depends on static pin/group/range tables from `pinctrl-amdisp.h`.

Risks:
- `pdev->dev.init_name = DRV_NAME` mutates the device name during probe, which is unusual and can affect label strings and bindings unexpectedly.
- Only three hardcoded offsets exist; `gpio_offset[gpio]` assumes `gpio < 3`.
- No pinmux/conf support is wired despite header definitions for functions/groups, so this is much closer to a fixed-function GPIO façade than a full mux driver.

Study notes:
- The hardware model appears to be “GPIO-like output bit at sparse MMIO offsets,” not a general-purpose pin controller.
- The gpio range names (`gpio0`..`gpio2`) are the main user-visible identifiers.
