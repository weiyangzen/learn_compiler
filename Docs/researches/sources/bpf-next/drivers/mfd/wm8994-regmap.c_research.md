# Research: sources/bpf-next/drivers/mfd/wm8994-regmap.c

Source group: `group-002299-bba1fd6a6af9`
Grouped report: `Docs/researches/groups/group-002299-bba1fd6a6af9_research.md`

## `sources/bpf-next/drivers/mfd/wm8994-regmap.c`
- Purpose: variant-specific register-cache metadata for WM1811, WM8994, and WM8958: reset defaults, readable register filters, volatile register filters, and exported `regmap_config` objects.
- Important symbols: `wm1811_defaults[]`, `wm8994_defaults[]`, `wm8958_defaults[]` are the cache baselines; `wm1811_readable_register()`, `wm8994_readable_register()`, `wm8958_readable_register()` gate legal register access; `wm*_volatile_register()` decide what must bypass cache; exported configs are `wm1811_regmap_config`, `wm8994_regmap_config`, `wm8958_regmap_config`, and the minimal `wm8994_base_regmap_config`.
- Dependencies/configuration: depends on WM8994 register-number macros from the public headers and on `struct wm8994` state via `dev_get_drvdata()` in `wm1811_volatile_register()`. All full configs use `REGCACHE_MAPLE`.
- Integration role: `wm8994-core.c` starts with `wm8994_base_regmap_config` just to talk over I2C, then reinitializes the cache with the correct exported config once chip ID/revision is known. That makes this file central to correct cache behavior and legal register coverage.
- Risks: the readable/volatile tables are large, hand-maintained switch statements and default arrays; omissions or wrong inclusions would silently corrupt cache sync semantics. `wm1811_volatile_register()` changes GPIO6 volatility based on `cust_id`/revision, so correct early population of driver state matters.
- Study notes: the hierarchy is incremental: WM8994 extends WM1811’s readable set, and WM8958 extends WM8994’s. The “base” config intentionally omits cache/readability rules because it is only used before variant detection.
