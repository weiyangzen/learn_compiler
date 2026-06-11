# Research: sources/bpf-next/drivers/mux/gpio.c

Source group: `group-002351-f113dbe56b93`
Grouped report: `Docs/researches/groups/group-002351-f113dbe56b93_research.md`

## `sources/bpf-next/drivers/mux/gpio.c`
- **Purpose:** Platform driver implementing mux state selection by driving a GPIO array as a binary selector.
- **Important symbols:** `struct mux_gpio { struct gpio_descs *gpios; }`; `mux_gpio_set()` converts integer state to bit values with `bitmap_from_arr32()` and sends them with `gpiod_multi_set_value_cansleep()`.
- **Dependencies:** GPIOLIB descriptor arrays, optional regulator `"mux"`, device properties (`idle-state`), mux core.
- **Integration role:** Creates one mux controller whose number of states is `BIT(pins)` where `pins = gpiod_count(dev, "mux")`.
- **Risks:** State encoding assumes GPIO order matches desired bit significance. `WARN_ON(pins != mux_gpio->gpios->ndescs)` flags descriptor mismatches but does not abort. Only a single controller is modeled even if hardware fans the same select lines into multiple physical muxes.
- **Study notes:** `idle-state` is optional and only honored if not `MUX_IDLE_AS_IS`; regulator enablement is optional but treated as an operational dependency if present and failing.
