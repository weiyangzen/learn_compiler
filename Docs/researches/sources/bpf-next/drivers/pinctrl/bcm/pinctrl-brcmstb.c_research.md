# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-brcmstb.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-brcmstb.c`
- **Purpose:** Generic Broadcom STB pinctrl-only implementation with per-pin mux selection and generic pull-up/pull-down pinconf.
- **Important symbols/config:** `struct brcmstb_pinctrl`; `brcmstb_pinctrl_fsel_{get,set}()` decode packed mux-bit metadata; `brcmstb_pull_config_{get,set}()` use packed pad-bit metadata; pinctrl/pinmux ops expose one group per pin.
- **Dependencies/integration:** Consumes `struct brcmstb_pdata` from SoC-specific files; uses generic DT pinconf mapping (`pinconf_generic_dt_node_to_map_all`) and adds a `pinctrl_gpio_range`.
- **Behavior notes:** Every pin name is also used as its group name. Function-group reporting is intentionally broad (`all pins`) and actual legality is enforced when `set_mux()` searches the pin’s allowed function list.
- **Risks:** `brcmstb_pinctrl_probe()` copies most fields from `pdata` but never assigns `pc->func_gpio`, even though free/GPIO-request/function-is-gpio paths depend on it. That is a visible integration bug in the generic layer.
- **Study notes:** This is the reusable engine behind BCM2712. The packed `mux_bit`/`pad_bit` encoding is the key abstraction to understand.
