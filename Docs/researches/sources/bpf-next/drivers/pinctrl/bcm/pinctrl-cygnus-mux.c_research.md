# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-cygnus-mux.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-cygnus-mux.c`
- **Purpose:** Broadcom Cygnus group-based IOMUX driver with optional per-pin GPIO override support for some pins.
- **Important symbols/config:** `struct cygnus_pin_group`, `struct cygnus_pin_function`, `struct cygnus_mux_log`; huge static pin/group/function inventories; two MMIO regions `base0` (group mux) and `base1` (GPIO override).
- **Dependencies/integration:** Uses generic pinctrl helpers for DT group mapping and exposes pinmux ops plus GPIO request/free hooks for pins whose `cygnus_gpio_mux.is_supported` is true.
- **Behavior notes:** `cygnus_pinmux_set()` writes a 3-bit alternate value into the group mux register and records the choice in `mux_log` to reject conflicting reconfiguration of the same mux slot. GPIO request/free toggles a per-pin override in the second register block.
- **Risks:** `cygnus_pinctrl_desc` is a mutable global whose `pins` pointer is replaced at probe time, which is fragile if multiple instances ever exist. `cygnus_gpio_disable_free()` logs via `dev_err`, so normal GPIO release is noisier than expected.
- **Study notes:** This file differs from the BCM63xx/brcmstb patterns by being strongly group-centric and by explicitly policing double-configuration through software state.
