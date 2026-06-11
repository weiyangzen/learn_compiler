# Research: sources/bpf-next/tools/gpio/lsgpio.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/gpio/lsgpio.c`
- Lists GPIO chips and per-line metadata from the GPIO chardev API. `list_device()` opens `/dev/<gpiochip>`, retrieves `gpiochip_info`, then iterates `GPIO_V2_GET_LINEINFO_IOCTL` across all lines.
- Important symbols: `struct gpio_flag flagnames[]`, `print_attributes()`, `GPIO_GET_CHIPINFO_IOCTL`, and `GPIO_V2_LINE_ATTR_ID_DEBOUNCE`. It depends on `/dev`, directory scanning, and `gpio-utils.h` only for `ARRAY_SIZE` and `check_prefix()`.
- Risks/study notes: useful as the discovery front-end for the other GPIO tools. The `while (ent = readdir(dp), ent)` pattern is deliberate C idiom but easy to misread during study.
