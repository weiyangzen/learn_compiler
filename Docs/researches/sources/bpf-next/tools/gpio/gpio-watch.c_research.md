# Research: sources/bpf-next/tools/gpio/gpio-watch.c

Source group: `group-004418-55b691e52b68`
Grouped report: `Docs/researches/groups/group-004418-55b691e52b68_research.md`

## `sources/bpf-next/tools/gpio/gpio-watch.c`
- Watches unrequested GPIO lines for metadata changes using `GPIO_V2_GET_LINEINFO_WATCH_IOCTL`. It opens a gpiochip node, registers watches for given offsets, then polls and reads `struct gpio_v2_line_info_changed` events forever.
- Important symbols: `GPIO_V2_LINE_CHANGED_{REQUESTED,RELEASED,CONFIG}` and `struct pollfd`. Dependencies are the gpiochip device node and the v2 GPIO UAPI.
- Risks/study notes: this tool monitors line ownership/config state, not signal edges; that makes it complementary to `gpio-event-mon`. CLI is intentionally minimal and does not support named-chip discovery.
