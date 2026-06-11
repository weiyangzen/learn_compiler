# Research: sources/bpf-next/drivers/clk/clkdev.c

Source group: `group-001101-061f4724f938`
Grouped report: `Docs/researches/groups/group-001101-061f4724f938_research.md`

## `sources/bpf-next/drivers/clk/clkdev.c`
Purpose: common-clock lookup glue for mapping `(dev_id, con_id)` pairs to `struct clk` / `struct clk_hw`, plus helpers to allocate, register, alias, and tear down lookup entries.

Important symbols/configuration: `clocks` global list, `clocks_mutex`, `clk_find()` fuzzy matcher with precedence `dev+con > dev-only > con-only`, `clk_get()` DT-first path via `of_clk_get_hw()`, `clkdev_add*()` registration helpers, `clkdev_create()/clkdev_hw_create()`, `clk_register_clkdev()` and `devm_clk_hw_register_clkdev()`. `MAX_DEV_ID` and `MAX_CON_ID` hard-limit dynamically allocated lookup strings.

Dependencies: common clock framework internals (`clk_hw_create_clk()`, `__clk_get_hw()`, `__clk_put()`), OF clock lookup, device-managed actions, list/mutex primitives.

Integration role: central bridge between provider-side clock registration and consumer-side `clk_get*()` lookup, including legacy string-based consumers and OF-backed consumers.

Risks: dynamic lookup creation silently degrades on overlong IDs by storing `"bad"` strings instead of failing; ties of equal specificity keep earlier list entries, so registration order matters; many callers elsewhere ignore registration return values, so failed lookups can surface later.

Study notes: this file is the lookup policy layer, not hardware control. The DT fast path in `clk_get()` only falls back to clkdev if OF lookup fails with something other than success or `-EPROBE_DEFER`.
