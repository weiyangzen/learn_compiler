# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-brcmstb.h

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-brcmstb.h`
- **Purpose:** Shared metadata format and macros for the generic Broadcom STB pinctrl drivers.
- **Important symbols/config:** `MUX_BIT_VALID`, `PAD_BIT_INVALID`; packing macros `MUX_BIT()`, `PAD_BIT()`, `GPIO_REGS()`, `EMMC_REGS()`, `AON_*`; `struct pin_regs`, `struct brcmstb_pin_funcs`, `struct brcmstb_pdata`.
- **Dependencies/integration:** Used by both the BCM2712 data file and the generic runtime implementation.
- **Behavior notes:** `struct brcmstb_pin_funcs` separates raw register selector width (`func_mask`) from logical function IDs (`funcs[]`), which is what lets the generic code present a large logical function namespace on top of 3-bit/4-bit fsel fields.
- **Risks:** The macros encode register/shift metadata into 16-bit values, so table authors must stay within that representation.
- **Study notes:** This header is effectively the ABI between SoC description tables and the generic brcmstb engine.
