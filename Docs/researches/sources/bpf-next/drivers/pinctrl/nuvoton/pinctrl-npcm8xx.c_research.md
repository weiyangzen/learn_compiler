# Research: sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-npcm8xx.c

Source group: `group-003015-5fd9fcc69f93`
Grouped report: `Docs/researches/groups/group-003015-5fd9fcc69f93_research.md`

## `sources/bpf-next/drivers/pinctrl/nuvoton/pinctrl-npcm8xx.c`
Purpose: NPCM8xx/NPCM845 successor to the NPCM7xx driver, again combining pinctrl, GPIO, and GPIO IRQ support, but with a wider mux matrix and explicit debounce timing support.

Important symbols/configuration: `struct npcm8xx_pincfg` expands each pin to 5 selectable functions. The big `NPCM8XX_GRPS`/`npcm8xx_pingroups[]`/`npcm8xx_funcs[]`/`pincfg[]` tables describe muxing and pad capabilities. `struct debounce_time`, `debounce_timing_setting()`, and `npcm_set_debounce()` add programmable debounce slot management per bank. Flags remain `GPI/GPO/SLEW/SLEWLPC` plus encoded drive strength.

Dependencies: same kernel subsystems as NPCM7xx, but syscon lookup is via DT phandle `nuvoton,sysgcr`. Child GPIO nodes still need `gpio-ranges`, MMIO, and IRQ resources.

Integration role: `npcm8xx_gpio_fw()` builds generic GPIO chips from firmware nodes, installs `add_pin_ranges`, and initializes per-bank debounce bookkeeping. `npcm8xx_setfunc()` updates up to five mux-register bits per pin. `npcm8xx_config_set_one()` extends generic pinconf with nanosecond-based debounce configuration. `npcm8xx_gpio_request_enable()` has special handling for pins whose “GPIO mode” is represented by `fn0` instead of `fn_gpio`.

Risks: same table-size maintenance risk as NPCM7xx. Debounce register programming is subtle: `DBNCS_offset = base + ... + (gpio / 4)` and later OR-based writes are hard to reason about and look easy to get wrong if two-bit selector fields need replacement rather than accumulation. `config_get()` has the same “0 means error” behavior. `pctrl->domain` is again referenced in free paths without visible initialization.

Study notes: compare this file side-by-side with `pinctrl-npcm7xx.c`; the shared structure is obvious, and the meaningful deltas are extra mux options, extra MFSEL registers, phandle-based syscon lookup, and the debounce allocator.
