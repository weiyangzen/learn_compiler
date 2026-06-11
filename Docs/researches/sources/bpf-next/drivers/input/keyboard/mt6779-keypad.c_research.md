# Research: sources/bpf-next/drivers/input/keyboard/mt6779-keypad.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/mt6779-keypad.c`
- Purpose: MediaTek keypad controller driver reading packed key state memory and translating to matrix events.
- Important symbols/config: state registers read through regmap bulk read from `MTK_KPD_MEM`; `calc_row_col` function pointer supports `mediatek,keys-per-group` modes 1 or 2; debounce configured in `MTK_KPD_DEBOUNCE`; matrix dimensions programmed into `MTK_KPD_SEL`.
- Dependencies/integration: platform MMIO wrapped in regmap, input matrix helper, mandatory keypad clock `"kpd"`, threaded IRQ, DT properties for rows/cols/debounce/wakeup.
- Risks/study notes: register bits are active-low (`1` means not pressed); code ignores upper 16 bits of each 32-bit MEM register; no PM callbacks are visible, so clock remains enabled for device lifetime via `devm_clk_get_enabled()`.
