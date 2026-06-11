# Research: sources/bpf-next/include/linux/gpio/forwarder.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/gpio/forwarder.h`
- Purpose: declares an abstraction for building a forwarding GPIO chip backed by existing `gpio_desc` objects.
- Important symbols/config: opaque `struct gpiochip_fwd`; lifecycle via `devm_gpiochip_fwd_alloc()`, `gpiochip_fwd_desc_add()/free()`, `gpiochip_fwd_register()`; forwarding operations mirror normal GPIO chip ops (`*_request`, `*_get_direction`, `*_direction_input/output`, `*_get/set(_multiple)`, `*_set_config`, `*_to_irq`).
- Dependencies/integration: depends on `struct device`, `gpio_desc`, and `gpio_chip`; intended to let a synthetic chip expose selected descriptors at chosen offsets.
- Risks: header exposes only API shape, so ownership/lifetime and locking rules are not visible here; callers must manage descriptor population before register.
- Study notes: `gpiochip_fwd_get_gpiochip()` and `gpiochip_fwd_get_data()` imply the forwarder wraps a real `gpio_chip` plus driver-private data.
