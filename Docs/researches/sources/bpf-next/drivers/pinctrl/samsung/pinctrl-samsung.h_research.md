# Research: sources/bpf-next/drivers/pinctrl/samsung/pinctrl-samsung.h

Source group: `group-003057-a1671439f6aa`
Grouped report: `Docs/researches/groups/group-003057-a1671439f6aa_research.md`

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-samsung.h`
- Purpose: core Samsung pinctrl ABI for this driver family: enums, register-packing helpers, runtime/init-time data structures, and extern declarations for SoC descriptor tables.
- Important symbols: `enum pincfg_type`, `PINCFG_PACK/UNPACK`, `enum eint_type`, `struct samsung_pin_bank_type`, `struct samsung_pin_bank_data`, `struct samsung_pin_bank`, `struct samsung_retention_{data,ctrl}`, `struct samsung_pin_ctrl`, and `struct samsung_pinctrl_drv_data`.
- Integration role: the generic driver consumes `samsung_pin_ctrl`/`samsung_pin_bank_data`; SoC files populate them; Exynos-specific code attaches `struct exynos_irq_chip *irq_chip` and per-bank `soc_priv`; GPIO/pinctrl subsystems interact through embedded `gpio_chip`, `irq_domain`, and `pinctrl_gpio_range`.
- Configuration details: bank metadata includes both legacy fixed EINT offsets and newer per-bank register offsets (`eint_con_offset`, `eint_mask_offset`, `eint_pend_offset`, `eint_fltcon_offset`), enabling the same core to support older Exynos and newer GS101/ExynosAuto layouts.
- Risks and study notes: this header is the real contract boundary of the subsystem; field semantics are overloaded across SoC generations, so when reading a backend, first identify which subset of bank fields it actually uses.
