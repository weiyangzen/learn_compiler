# Research: sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32mp135.c

Source group: `group-003062-5d27416af0b3`
Grouped report: `Docs/researches/groups/group-003062-5d27416af0b3_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/pinctrl-stm32mp135.c`
- Purpose: SoC-specific pin database and driver wrapper for STM32MP135. The file is almost entirely `stm32mp135_pins[]`, a static alternate-function table consumed by the shared STM32 pinctrl core.
- Important symbols: `STM32_PIN(...)` entries pair `PINCTRL_PIN(id, "PXn")` with numbered `STM32_FUNCTION()` mux selections; `stm32mp135_match_data` sets `.pins`, `.npins`, and `.secure_control = true`; `stm32mp135_pctrl_match[]` binds `"st,stm32mp135-pinctrl"`.
- Dependencies: relies on `pinctrl-stm32.h` for descriptor macros plus shared callbacks `stm32_pctl_probe`, `stm32_pinctrl_suspend`, and `stm32_pinctrl_resume`; Linux OF/platform infrastructure provides DT matching and driver registration.
- Integration role: this file does not implement mux logic itself. It supplies metadata to the generic STM32 pinctrl driver through `of_device_id.data`, then registers a built-in `platform_driver` at `arch_initcall()` time.
- Risks: correctness is data-driven, so any bad pin number, alternate-function index, or function string silently misdescribes hardware; `.secure_control = true` means common code will likely take a security-aware register path, so using the wrong compatible would matter.
- Study notes: unlike STM32MP157/257, this table has no package mask filtering and no separate Z-bank controller; pin IDs are descriptor-defined, not implied by dense array position.
