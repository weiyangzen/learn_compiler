# Research: sources/bpf-next/tools/gpio/gpio-event-mon.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/gpio/gpio-event-mon.c`
- Userspace GPIO edge monitor built on the v2 character-device API. `main()` parses line offsets and config flags, fills `struct gpio_v2_line_config`, then `monitor_device()` requests lines, reads initial values, and streams `struct gpio_v2_line_event`.
- Important symbols: `EDGE_FLAGS`, `gpiotools_request_line()`, `gpiotools_get_values()`, and per-line debounce via `config.attrs[attr]` with `GPIO_V2_LINE_ATTR_ID_DEBOUNCE`. It depends on `/dev/<gpiochip>`, `<linux/gpio.h>`, and helpers from `gpio-utils.h`.
- Risks/study notes: `errno == -EAGAIN` is likely wrong because `errno` is positive, so the nonblocking retry path looks broken. `config.num_attrs` is incremented without any visible bounds check against the kernel struct’s attr capacity.
