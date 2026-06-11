# Research: sources/bpf-next/drivers/gpio/gpiolib-of.c

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-of.c`
Purpose: Open Firmware / Device Tree GPIO lookup, flag translation, compatibility quirks, gpio-hog dynamic handling, and pin range registration.

Important symbols/configuration:
- Lookup/count: `of_find_gpio()`, `of_gpio_count()`, `of_get_named_gpiod_flags()`.
- Flag mapping: private `enum of_gpio_flags`, `of_convert_gpio_flags()`.
- Quirk layers: `of_gpio_flags_quirks()`, `of_find_gpio_rename()`, `of_find_mt2701_gpio()`, `of_find_trigger_gpio()`.
- Chip helpers: `of_gpiochip_add/remove()`, `of_gpiochip_get_lflags()`, `of_gpiochip_instance_match()`.
- Translation defaults: `of_gpio_twocell_xlate()`, `of_gpio_threecell_xlate()`.
- Optional dynamic hog notifier: `gpio_of_notifier`.

Dependencies/integration:
- Uses OF phandle parsing, pinctrl range APIs, regulator/SPI/MMC/etc. compatibility-specific quirks guarded by Kconfig.
- Bridges DT lookup results into gpiolib descriptor and lookup-flag semantics.
- Works with chip-provided `of_xlate` and optional `of_node_instance_match`.

Risks:
- Large quirk surface for legacy bindings and wrong historical polarity definitions; behavior depends on many unrelated Kconfig symbols.
- Shared assumptions about 2-cell/3-cell bindings can silently skip unusual controllers.
- Pin range parsing/trimming is easy to misread; off-by-one or bad DT data impacts mux integration.

Study notes:
- Separate “normal property lookup” from “quirk fallback” mentally.
- `of_gpio_flags_quirks()` is where Linux intentionally overrides DT-specified semantics for compatibility.
- `of_gpiochip_add()` also marks gpio-hog child nodes populated.
