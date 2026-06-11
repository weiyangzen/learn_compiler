# Research: sources/bpf-next/tools/gpio/gpio-utils.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/gpio/gpio-utils.c`
- Shared helper library for GPIO tools, wrapping the v2 chardev ioctls and offering both persistent-fd APIs (`request_line`, `get_values`, `set_values`) and one-shot convenience APIs (`get`, `gets`, `set`, `sets`).
- Important symbols: `gpiotools_request_line()`, `gpiotools_gets()`, `gpiotools_sets()`, and constant `CONSUMER`. Dependencies are `/dev/<gpiochip>`, `GPIO_V2_GET_LINE_IOCTL`, `GPIO_V2_LINE_{GET,SET}_VALUES_IOCTL`, and bit helpers from `gpio-utils.h`.
- Risks/study notes: comments say “return the errno” but implementations return negative errno-style values. `gpiotools_gets()` does not zero-initialize `lv.mask`/`lv.bits` before setting bits, which is a visible correctness risk.
