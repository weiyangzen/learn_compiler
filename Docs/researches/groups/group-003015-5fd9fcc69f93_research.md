## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-npcm7xx.c`
Purpose: builtin Nuvoton NPCM7xx BMC pinctrl + GPIO + GPIO-IRQ driver, matched by `nuvoton,npcm750-pinctrl`. It wires per-bank GPIO MMIO with a syscon-backed GCR mux register block.

Important symbols/configuration: `struct npcm7xx_gpio`, `struct npcm7xx_pinctrl`, and the large `pincfg[]` table drive nearly everything. `NPCM7XX_GRPS`, `npcm7xx_groups[]`, `npcm7xx_funcs[]`, and `npcm7xx_pins[]` define the mux model; `NPCM7XX_PINCFG()` entries map each pin to up to 3 mux choices plus flags like `GPI`, `GPO`, `SLEW`, `SLEWLPC`, and encoded drive strengths via `DSTR()`.

Dependencies: Linux pinctrl, gpio-generic, irqchip, regmap/syscon, and firmware-node GPIO child parsing. Probe requires a syscon compatible lookup for `"nuvoton,npcm750-gcr"`, per-bank child nodes with `gpio-ranges`, MMIO resources, and IRQs.

Integration role: `npcm7xx_setfunc()` toggles GCR bits for selected functions; `npcm7xx_gpio_of()` instantiates generic GPIO chips and wraps their request/direction hooks through pinctrl helpers; `npcm7xx_gpio_register()` attaches a chained GPIO irqchip per bank; `npcm7xx_config_{get,set}` expose pulls, direction, open-drain/push-pull, debounce enable, slew, and drive strength.

Risks: the hand-maintained mux tables are large and easy to desynchronize. `npcm7xx_pinmux_set_mux()` passes `group` into `npcm7xx_setfunc()` instead of `function`; it works only because function/group enum ordering is intentionally mirrored here. `config_get()` treats `rc == 0` as failure, so valid “false/off” reads come back as `-EINVAL`. `pctrl->domain` is used in GPIO free paths but is not initialized in visible code.

Study notes: this file is mostly a data-driven SoC description wrapped around gpio-generic. The fastest way to understand behavior is to trace one pin through `pincfg[]`, `npcm7xx_pins[]`, and the relevant group/function arrays.

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-npcm8xx.c`
Purpose: NPCM8xx/NPCM845 successor to the NPCM7xx driver, again combining pinctrl, GPIO, and GPIO IRQ support, but with a wider mux matrix and explicit debounce timing support.

Important symbols/configuration: `struct npcm8xx_pincfg` expands each pin to 5 selectable functions. The big `NPCM8XX_GRPS`/`npcm8xx_pingroups[]`/`npcm8xx_funcs[]`/`pincfg[]` tables describe muxing and pad capabilities. `struct debounce_time`, `debounce_timing_setting()`, and `npcm_set_debounce()` add programmable debounce slot management per bank. Flags remain `GPI/GPO/SLEW/SLEWLPC` plus encoded drive strength.

Dependencies: same kernel subsystems as NPCM7xx, but syscon lookup is via DT phandle `nuvoton,sysgcr`. Child GPIO nodes still need `gpio-ranges`, MMIO, and IRQ resources.

Integration role: `npcm8xx_gpio_fw()` builds generic GPIO chips from firmware nodes, installs `add_pin_ranges`, and initializes per-bank debounce bookkeeping. `npcm8xx_setfunc()` updates up to five mux-register bits per pin. `npcm8xx_config_set_one()` extends generic pinconf with nanosecond-based debounce configuration. `npcm8xx_gpio_request_enable()` has special handling for pins whose “GPIO mode” is represented by `fn0` instead of `fn_gpio`.

Risks: same table-size maintenance risk as NPCM7xx. Debounce register programming is subtle: `DBNCS_offset = base + ... + (gpio / 4)` and later OR-based writes are hard to reason about and look easy to get wrong if two-bit selector fields need replacement rather than accumulation. `config_get()` has the same “0 means error” behavior. `pctrl->domain` is again referenced in free paths without visible initialization.

Study notes: compare this file side-by-side with `pinctrl-npcm7xx.c`; the shared structure is obvious, and the meaningful deltas are extra mux options, extra MFSEL registers, phandle-based syscon lookup, and the debounce allocator.

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-wpcm450.c`
Purpose: pinctrl/GPIO driver for the older WPCM450 BMC. Unlike the NPCM drivers, GPIO event/interrupt registers are centralized, while GPIO data/config registers are bank-specific.

Important symbols/configuration: `struct wpcm450_bank` is the core hardware description: pin ranges, register offsets, and IRQ-bit mapping per bank. `struct wpcm450_pinctrl` adds a raw spinlock and `both_edges` bitmap for dual-edge emulation. `struct wpcm450_pincfg` plus `INV` encodes up to two mux choices per pin, including inverted MFSEL semantics for some selections.

Dependencies: pinctrl, gpio-generic, chained IRQ handling, syscon lookup of `"nuvoton,wpcm450-gcr"`, and a platform MMIO resource for the shared GPIO block. The file includes `../core.h` and uses firmware child nodes for bank registration.

Integration role: `wpcm450_setfunc()` updates GCR mux bits per group. `wpcm450_gpio_register()` instantiates each bank from `wpcm450_banks[]`, including input-only banks via `GPIO_GENERIC_NO_OUTPUT`. IRQ handling goes through centralized `GPEV*` registers; `wpcm450_gpio_fix_evpol()` emulates `IRQ_TYPE_EDGE_BOTH` by flipping polarity after each observed edge. Pinconf support is minimal: only debounce on GPIOs 0-15.

Risks: `wpcm450_irq_bitnum_to_gpio()` uses `>` instead of `>=` for the upper bound, which looks like a one-off acceptance bug. Dual-edge emulation is inherently race-sensitive and depends on repeated read/flip/read loops under tight locking. Several mux groups are empty or placeholder-like, e.g. `mben_pins[] = {}` and many `none`/`DVO` entries.

Study notes: this driver is much more bank-metadata-centric than the NPCM ones. IRQ capability is limited to a subset of GPIOs, so `wpcm450_banks[]` is the first table to inspect when debugging interrupts.

## `sources/bpf-next/drivers/pinctrl/nxp/Kconfig`
Purpose: Kconfig plumbing for NXP S32 pinctrl drivers.

Important symbols/configuration: hidden core symbol `PINCTRL_S32CC` depends on `ARCH_S32 && OF` and selects `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GENERIC_PINCONF`, and `REGMAP_MMIO`. User-facing `PINCTRL_S32G2` also depends on `ARCH_S32 && OF`, selects the core, and enables the S32G2 family driver.

Integration role: this split mirrors the code layout: common core in `pinctrl-s32cc.c`, SoC wrapper in `pinctrl-s32g2.c`.

Risks: `PINCTRL_S32CC` is non-prompted, so it only exists through SoC-specific selection. Any future S32 SoC must add its own visible symbol and select the core.

Study notes: nothing dynamic here; it is purely build-time composition.

## `sources/bpf-next/drivers/pinctrl/nxp/Makefile`
Purpose: object build mapping for the NXP S32 pinctrl code.

Important symbols/configuration: `CONFIG_PINCTRL_S32CC` builds `pinctrl-s32cc.o`; `CONFIG_PINCTRL_S32G2` builds `pinctrl-s32g2.o`.

Integration role: the Makefile enforces the same split as Kconfig: reusable core plus SoC-specific frontend.

Risks: low. The only real failure mode is config drift between Kconfig and object ownership.

Study notes: useful when tracing whether a bug belongs to the common core or the S32G2-specific data file.

## `sources/bpf-next/drivers/pinctrl/nxp/pinctrl-s32.h`
Purpose: shared definitions for the NXP S32 pinctrl family.

Important symbols/configuration: `struct s32_pin_group` extends generic `struct pingroup` with `pin_sss`, one source-signal-select value per pin. `struct s32_pin_range` describes a valid pin-ID window for one MMIO region. `struct s32_pinctrl_soc_data` packages static SoC data; `struct s32_pinctrl_soc_info` holds runtime-parsed groups/functions. Macros `S32_PINCTRL_PIN()` and `S32_PIN_RANGE()` reduce SoC table boilerplate.

Dependencies: consumers need Linux pinctrl types and a `platform_device`. The common core exposes `s32_pinctrl_probe()` plus PM helpers `s32_pinctrl_suspend()`/`resume()`.

Integration role: `pinctrl-s32g2.c` supplies `s32_pinctrl_soc_data`; `pinctrl-s32cc.c` allocates and fills `s32_pinctrl_soc_info` from DT.

Risks: `pin_sss` must stay aligned with `pingroup.data.pins`; the header does not enforce that invariant.

Study notes: this header is the conceptual map of the S32 design: static SoC inventory + DT-derived groups/functions + common core.

## `sources/bpf-next/drivers/pinctrl/nxp/pinctrl-s32cc.c`
Purpose: common S32 Common Chassis pinctrl core. It parses DT pinmux groups, maps discontiguous pin-ID ranges onto regmaps, applies mux/pad settings, handles GPIO handoff, and saves/restores active pads across suspend.

Important symbols/configuration: `S32_PIN_ID_SHIFT`/`get_pin_no()`/`get_pin_func()` define DT `pinmux` encoding. MSCR bit definitions (`S32_MSCR_*`) drive pinconf translation. `struct s32_pinctrl_mem_region` ties a regmap to a pin-ID range. `struct gpio_pin_config` stores pre-GPIO pad configs for later restoration. `s32_pinctrl_probe_dt()` creates one regmap per platform resource and parses child DT nodes into `functions` and `groups`.

Dependencies: regmap-mmio, OF parsing, generic pinctrl/pinconf helpers, `pinctrl-utils`, and caller-provided `s32_pinctrl_soc_data`. The driver expects SoC pin IDs to be partitioned into the provided `mem_pin_ranges`.

Integration role: `s32_pmx_set()` updates only SSS bits for a group. `s32_pmx_gpio_request_enable()` saves the full current register, then clears SSS to switch to GPIO; `gpio_disable_free()` restores the saved register. `s32_parse_pincfg()` converts generic pinconf requests into MSCR bits. `s32_pconf_group_set()` applies a group config write across all pins. PM save/restore only covers pins currently owned by mux or GPIO users.

Risks: `S32_PINCONF_OVERWRITE` sets `mask = ~S32_MSCR_SSS_MASK`, so group config writes clear every non-SSS bit not explicitly re-added in `configs`; DT group configs therefore need to be complete, not incremental. The saved GPIO-config list relies on balanced request/free lifetimes. `support_slew[]` is a hard-coded lookup with sparse valid values. `s32_regmap_config` is static and mutated during probe, which is okay in this context but not an immutable template.

Study notes: this is the actual logic-heavy S32 file; the SoC-specific driver mostly feeds it pin tables and valid pin ranges. The most important path is DT `pinmux` parsing into `grp->pin_sss` and later `s32_pmx_set()`.

## `sources/bpf-next/drivers/pinctrl/nxp/pinctrl-s32g2.c`
Purpose: S32G2-specific data wrapper around the common S32 core. It enumerates all exposed SIUL2 MSCR and IMCR pin IDs, declares valid ID ranges, and registers a built-in platform driver.

Important symbols/configuration: the massive `enum s32_pins` lists both output-capable MSCR pads and input-mux IMCR selectors. `s32_pinctrl_pads_siul2[]` publishes those IDs as pinctrl pins. `s32_pin_ranges_siul2[]` splits the space into six discontiguous windows, matching six MMIO resources. `s32_pinctrl_data` packages this for the common probe path. Match string is `"nxp,s32g2-siul2-pinctrl"`.

Dependencies: `pinctrl-s32.h`, OF match data, and the common `s32_pinctrl_probe()`/PM helpers from `pinctrl-s32cc.c`.

Integration role: `s32g_pinctrl_probe()` just fetches `soc_data` from match data and delegates. PM ops forward suspend/resume to the shared core.

Risks: the file is almost entirely hand-maintained numeric inventory. Any mismatch between `enum` values, `s32_pinctrl_pads_siul2[]`, `s32_pin_ranges_siul2[]`, and platform resources will break region lookup or expose wrong pins. There is no local logic to validate those tables beyond what the common core catches.

Study notes: understand this file as a hardware database, not an algorithmic driver. The distinction between MSCR pin IDs and IMCR selector IDs is central to how the common core can treat both as “pins” in DT `pinmux` arrays.
