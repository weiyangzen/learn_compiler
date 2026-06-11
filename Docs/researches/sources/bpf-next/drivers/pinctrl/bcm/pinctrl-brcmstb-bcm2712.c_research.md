# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-brcmstb-bcm2712.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-brcmstb-bcm2712.c`
- **Purpose:** BCM2712-specific data tables for the generic `brcmstb` pinctrl engine, covering C0/D0 silicon and main/AON domains.
- **Important symbols/config:** `enum bcm2712_funcs`; large `pin_regs` arrays mapping each pin to mux/pad bit locations; `brcmstb_pin_funcs` tables mapping fsel slots to logical function IDs; four `brcmstb_pdata` instances selected by DT compatible.
- **Dependencies/integration:** Delegates all runtime behavior to `brcmstb_pinctrl_probe()` from `pinctrl-brcmstb.c`; depends on macros from `pinctrl-brcmstb.h` like `GPIO_REGS`, `EMMC_REGS`, `AON_GPIO_PIN`, `BRCMSTB_PIN`.
- **Behavior notes:** Main GPIO domains include normal GPIO and dedicated eMMC pads; AON domains include `aon_gpio*` plus “safe GPIO” pins exposed as numbers offset by 32. D0 tables are intentionally sparse and non-contiguous relative to C0.
- **Risks:** All correctness is table-driven. Visible non-existent D0 AON pins are encoded as `_` placeholders, so any mismatch between `func_count`, pin tables, and compatible selection would surface only at runtime.
- **Study notes:** Treat this as hardware description rather than logic; the fastest way to study it is to follow one compatible block end-to-end (`*_pdata` -> pin descs -> regs -> funcs).
