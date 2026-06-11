# Research: sources/bpf-next/drivers/input/keyboard/gpio_keys_polled.c

Source group: `group-002018-5b1b54dc4d60`
Grouped report: `Docs/researches/groups/group-002018-5b1b54dc4d60_research.md`

## `sources/bpf-next/drivers/input/keyboard/gpio_keys_polled.c`
- Purpose: polled counterpart to `gpio_keys.c` for GPIO lines without interrupt capability, with support for key/relative/absolute events.
- Important symbols/config: `struct gpio_keys_polled_dev`, per-button `last_state/count/threshold`, DT parsing via `gpio_keys_polled_get_devtree_pdata()`, mandatory `poll-interval`, optional `debounce-interval`.
- Dependencies/integration: uses polled input, GPIO descriptors or legacy GPIO numbers, `gpio_keys_platform_data`, and firmware child nodes.
- Risks: wakeup is explicitly unsupported; debounce is implemented as a poll-count threshold, so latency and event repetition depend on poll interval; relative/absolute buttons require zeroing unseen axes after each poll.
- Study notes: `gpio_keys_polled_check_state()` is used both at startup and during steady-state polling; EV_ABS ranges are synthesized from all buttons sharing the same ABS code.
