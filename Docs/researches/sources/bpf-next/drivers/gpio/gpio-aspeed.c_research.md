# Research: sources/bpf-next/drivers/gpio/gpio-aspeed.c

Source group: `group-001308-4b71f093de15`
Grouped report: `Docs/researches/groups/group-001308-4b71f093de15_research.md`

## `sources/bpf-next/drivers/gpio/gpio-aspeed.c`
- Purpose: main Aspeed GPIO controller driver covering multiple SoC generations, with GPIO/IRQ/debounce support and optional coprocessor ownership arbitration for shared banks.
- Important symbols/config: `struct aspeed_gpio_config` captures generation-specific bank props, llops, debounce timer map, and whether write-latch caching (`dcache`) is required; helpers `have_gpio/have_input/have_output` mask holes in sparse banks; debounce allocation tracks timer sharing with `offset_timer[]` and `timer_users[]`; exported symbols expose coprocessor handshake and bank ownership APIs.
- Dependencies/integration/risk/study notes: integrates MMIO, pinctrl, runtime clock access for debounce timing, chained IRQ handling, and optional external coprocessor callbacks; this file is one of the most architecture-heavy pieces here, and the main study areas are generation-4 vs generation-7 low-level ops, debounce timer allocation policy, and command-source switching for ColdFire/ARM arbitration.
