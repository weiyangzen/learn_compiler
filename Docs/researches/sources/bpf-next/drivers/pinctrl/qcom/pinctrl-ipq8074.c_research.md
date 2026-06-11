# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq8074.c

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq8074.c`
- Purpose: IPQ8074 TLMM data for 70 GPIOs, combining QPIC flash, multiple BLSP engines, audio/PCM, QDSS trace banks, PCIe0/1, LEDs/PWM, LDO control, and wireless coexistence signals.
- Important symbols/configuration: `enum ipq8074_functions` includes both “whole bus” muxes (`blsp3_spi`) and per-chip-select variants (`blsp3_spi0`..`spi3`), plus `wci2a`..`wci2d`; `ipq8074_groups[]` preserves one group per GPIO 0-69; `ipq8074_pinctrl.ngpios = 70`.
- Dependencies/integration: standard MSM pinctrl hookup through `msm_pinctrl_probe()` and compatible `qcom,ipq8074-pinctrl`.
- Risks: there is substantial overlap between QPIC, BLSP5, MAC sideband, QDSS CTI, and coexistence functions on low GPIOs, so incorrect mux selection can affect boot flash or radio wiring. The many similarly named `mac*_sa*` and `wci2*` functions are easy to misread.
- Study notes: the table shows a clear split: low pins are flash/trace/coexistence heavy, mid pins are audio/serial, high pins are PCIe/PTA/clock/debug. It is structurally close to `ipq6018` but with different peripheral mix and fewer pins.
