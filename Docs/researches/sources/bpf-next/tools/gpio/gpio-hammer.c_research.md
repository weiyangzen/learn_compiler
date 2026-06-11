# Research: sources/bpf-next/tools/gpio/gpio-hammer.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/gpio/gpio-hammer.c`
- Simple GPIO output exerciser: requests one or more lines as outputs, toggles all bits once per second, and prints current states with a spinner. It demonstrates repeated `GET/SET_VALUES` use on an already-requested line fd.
- Important symbols: `hammer_device()`, `gpiotools_request_line()`, `gpiotools_change_bit()`, `gpiotools_set_values()`, and `gpiotools_get_values()`. CLI uses repeated `-o` offsets, `-n` device, and optional `-c` loop count.
- Risks/study notes: it uses legacy `GPIOHANDLES_MAX`, while the rest of this directory uses v2 APIs and `GPIO_V2_LINES_MAX`; that mix is worth checking against current headers. The printed over-limit message likely overcounts by one because `i` is incremented after parsing.
