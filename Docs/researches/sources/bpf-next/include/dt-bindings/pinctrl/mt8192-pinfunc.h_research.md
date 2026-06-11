# Research: sources/bpf-next/include/dt-bindings/pinctrl/mt8192-pinfunc.h

Source group: `group-003735-88814c520f43`
Grouped report: `Docs/researches/groups/group-003735-88814c520f43_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/mt8192-pinfunc.h`
- **Purpose:** MT8192 DT binding header for pin multiplexing, covering a larger pin space from `GPIO0` through `GPIO219`.
- **Important symbols/configuration:** Uses the same encoded macro scheme and exposes a very wide mux surface: `SPI0..7`, many `I2S` banks (`I2S0/1/2/3/5/6/7/8/9`), `TDM_*`, `DMIC*`, `MSDC0/1/2`, `PCIE_*`, `BPI_BUS*`, `MIPI*_D_*`, `SPMI_*`, `PWRAP_SPI0_*`, modem/SCP/SSPM/APU/MCUPM/IPU/ADSP/MD32 JTAG and UART routes, plus numerous `DBG_MON_*`.
- **Dependencies:** Includes `"mt65xx.h"` for `MTK_PIN_NO()`. No local enums or helpers beyond the macros.
- **Integration role:** Acts as the symbolic contract between MT8192 DTS pinctrl settings and the SoC pinctrl driver’s mux selector tables. Any numeric change here would alter DT-compiled pin assignments.
- **Risks:** This file is especially error-prone because many pins offer multiple related serial/audio/debug options with only alt-index differences. There are also several repeated logical signals across different pads (`IDDIG`, `USB_DRVVBUS`, `SRCLKENAI*`, `GPS_L1_ELNA_EN`, `CONN_TCXOENA_REQ`), so searching by signal name alone can mislead reviewers.
- **Study notes:** MT8192 has a strong audio/debug flavor: contiguous blocks around `31`-`39`, `96`-`113`, and `196`-`219` are dense with I2S/TDM/DMIC/audiobus definitions. Mid-file ranges also show rich connectivity and RF control (`BPI`, `MIPI`, `CONN_*`, `ANT_SEL*`), which is useful when tracing board bring-up or wireless coexistence issues.
