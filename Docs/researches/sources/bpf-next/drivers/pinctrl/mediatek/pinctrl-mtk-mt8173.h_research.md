# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8173.h

Source group: `group-003008-06f04fb89565`
Grouped report: `Docs/researches/groups/group-003008-06f04fb89565_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mtk-mt8173.h`
- Purpose: MT8173 SoC pinmux table in the older `mtk_desc_pin` format. It describes `mtk_pins_mt8173[]` with a broad mix of external interrupts, audio, display, storage, UART, keypad, HDMI, PMIC wrap, and JTAG/debug functions.
- Important symbols/configuration: Same core macro style as other pre-Paris headers: `PINCTRL_PIN`, `MTK_EINT_FUNCTION`, and `MTK_FUNCTION`. Many pins have compact but dense multiplexing, especially around audio (`I2S0/1/2/3`, `PCM1`, `AUD_*`), serial ports, and debug monitor functions like `DBG_MON_A_*` / `DBG_MON_B_*`.
- Dependencies: Includes `<linux/pinctrl/pinctrl.h>` and `pinctrl-mtk-common.h`. The visible code is purely declarative data; no register definitions or helper functions appear here.
- Integration role: Serves as the source-of-truth mux map for MT8173 pinctrl support. Device-tree bindings and pin state setup depend on the exact mode numbers and string names encoded here.
- Risks: Several pins repeat or closely mirror functions with different suffix conventions (`I2S1_DO_1`, `I2S1_DO_2`, `SPI_CK_0_`, `SPI_CK_1_`, etc.), so transcription errors would be easy and hard to catch. Some labels include odd spacing/punctuation (`" MRG_CLK"`, trailing underscores in debug names), which again is likely cosmetic but could matter to tooling or string-based tests.
- Study notes: MT8173 is a transitional-looking header: still old-style `mtk_desc_pin`, but already very rich in multiplexed multimedia and debug paths. Compared with MT8167, it places more emphasis on multiple I2S blocks, PMIC wrap, and several dedicated SD controllers (`MSDC0-3`) without the separate EINT routing table style seen in MT6878.
