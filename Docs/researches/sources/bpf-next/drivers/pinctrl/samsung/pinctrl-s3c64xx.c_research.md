# Research: sources/bpf-next/drivers/pinctrl/samsung/pinctrl-s3c64xx.c

Source group: `group-003057-a1671439f6aa`
Grouped report: `Docs/researches/groups/group-003057-a1671439f6aa_research.md`

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-s3c64xx.c`
- Purpose: S3C64xx-specific Samsung pinctrl backend, including its own external GPIO interrupt and wakeup-EINT0 handling distinct from Exynos.
- Important symbols: bank-type variants (`bank_type_4bit*`, `bank_type_2bit*`) and `PIN_BANK_*` macros define older register layouts and EINT function selectors; `s3c64xx_eint_gpio_init()` wires grouped GPIO EINT service-register dispatch, while `s3c64xx_eint_eint0_init()` manages dedicated wakeup EINT0-27 domains and chained handlers.
- Interrupt model: GPIO EINTs use service register decoding (`SERVICE_REG`) to identify group/pin at runtime; wakeup EINT0 lines are split across four chained parent IRQs with explicit demux ranges (`0-3`, `4-11`, `12-19`, `20-27`).
- Integration role: exports `s3c64xx_of_data` with one controller instance, custom pull encoding via `s3c64xx_pud_value_init()`, and its own EINT init hooks; the generic Samsung core still provides pinctrl/gpio registration and suspend framework.
- Risks and study notes: this backend does not reuse Exynos helpers, so old-S3C behavior must be analyzed separately; register/bitfield math is highly SoC-specific and dense, making it a likely source of regressions when changing masks, offsets, or bank definitions.
