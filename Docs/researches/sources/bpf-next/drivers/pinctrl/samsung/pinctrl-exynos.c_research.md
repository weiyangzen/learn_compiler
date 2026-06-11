# Research: sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos.c

Source group: `group-003057-a1671439f6aa`
Grouped report: `Docs/researches/groups/group-003057-a1671439f6aa_research.md`

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos.c`
- Purpose: Exynos-specific interrupt, wakeup-mask, suspend/resume, and retention-control implementation shared by the descriptor files.
- Important symbols: `struct exynos_irq_chip` wraps `irq_chip` plus register layout and wake-mask programming; `exynos_irq_mask/unmask/ack/set_type/request_resources/release_resources` implement per-pin GPIO/WKUP IRQ handling; `exynos_eint_gpio_init()` and `exynos_eint_wkup_init()` build IRQ domains and chained handlers; `exynos_retention_init()` installs regmap-backed retention control.
- Wakeup handling: `eint_wake_mask_values[MAX_WAKEUP_REG]` is the global software shadow for PMU wake masks; `exynos_wkup_irq_set_wake()` handles classic single-register SoCs, `gs101_wkup_irq_set_wake()` handles multi-register numbering, and `*_set_eint_wakeup_mask()` writes masks through PMU regmap or S5PV210 raw MMIO.
- Suspend/resume role: generic `exynos_pinctrl_suspend/resume()` save and restore EINT registers for GPIO banks, while `gs101_*` additionally flips filter mode between digital and analog on wakeup banks; `exynosautov920_*` uses per-bank offset fields instead of fixed legacy offsets.
- Risks and study notes: global state (`eint_wake_mask_values`, `eint_num`) is shared across all matched controllers in this translation unit, so behavior is cross-controller rather than per-instance; probe-time IRQ setup is dynamic and bank-type-sensitive, so descriptor bugs surface here as bad IRQ domains, wrong wake numbering, or restore-path register mismatches.
