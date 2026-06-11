# Research: sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186-clk.c

Source group: `group-004392-81467673ade5`
Grouped report: `Docs/researches/groups/group-004392-81467673ade5_research.md`

## `sources/bpf-next/sound/soc/sof/mediatek/mt8186/mt8186-clk.c`
- Purpose: MT8186 DSP clock acquisition and enable/disable sequencing.
- Important symbols/configuration: `adsp_clks[]` names `audiodsp` and `adsp_bus`; `mt8186_adsp_init_clock()` resolves them with `devm_clk_get()`; `mt8186_adsp_clock_on()` enables clocks then programs `ADSP_CK_EN` and `ADSP_UART_CTRL`; `mt8186_adsp_clock_off()` clears those registers and disables clocks.
- Dependencies/integration: uses `struct adsp_priv` from `hw_pdata`, register definitions from `mt8186.h`, and MMIO helpers from `ops.h`.
- Risks: rollback exists only for clock-enable failures, not for later register-programming issues; clock names are DT/clock-provider ABI.
- Study notes: register writes after clock enable show which functional blocks must be live before booting the DSP.
