# Research: sources/bpf-next/drivers/pinctrl/nxp/pinctrl-s32cc.c

Source group: `group-003015-5fd9fcc69f93`
Grouped report: `Docs/researches/groups/group-003015-5fd9fcc69f93_research.md`

## `sources/bpf-next/drivers/pinctrl/nxp/pinctrl-s32cc.c`
Purpose: common S32 Common Chassis pinctrl core. It parses DT pinmux groups, maps discontiguous pin-ID ranges onto regmaps, applies mux/pad settings, handles GPIO handoff, and saves/restores active pads across suspend.

Important symbols/configuration: `S32_PIN_ID_SHIFT`/`get_pin_no()`/`get_pin_func()` define DT `pinmux` encoding. MSCR bit definitions (`S32_MSCR_*`) drive pinconf translation. `struct s32_pinctrl_mem_region` ties a regmap to a pin-ID range. `struct gpio_pin_config` stores pre-GPIO pad configs for later restoration. `s32_pinctrl_probe_dt()` creates one regmap per platform resource and parses child DT nodes into `functions` and `groups`.

Dependencies: regmap-mmio, OF parsing, generic pinctrl/pinconf helpers, `pinctrl-utils`, and caller-provided `s32_pinctrl_soc_data`. The driver expects SoC pin IDs to be partitioned into the provided `mem_pin_ranges`.

Integration role: `s32_pmx_set()` updates only SSS bits for a group. `s32_pmx_gpio_request_enable()` saves the full current register, then clears SSS to switch to GPIO; `gpio_disable_free()` restores the saved register. `s32_parse_pincfg()` converts generic pinconf requests into MSCR bits. `s32_pconf_group_set()` applies a group config write across all pins. PM save/restore only covers pins currently owned by mux or GPIO users.

Risks: `S32_PINCONF_OVERWRITE` sets `mask = ~S32_MSCR_SSS_MASK`, so group config writes clear every non-SSS bit not explicitly re-added in `configs`; DT group configs therefore need to be complete, not incremental. The saved GPIO-config list relies on balanced request/free lifetimes. `support_slew[]` is a hard-coded lookup with sparse valid values. `s32_regmap_config` is static and mutated during probe, which is okay in this context but not an immutable template.

Study notes: this is the actual logic-heavy S32 file; the SoC-specific driver mostly feeds it pin tables and valid pin ranges. The most important path is DT `pinmux` parsing into `grp->pin_sss` and later `s32_pmx_set()`.
