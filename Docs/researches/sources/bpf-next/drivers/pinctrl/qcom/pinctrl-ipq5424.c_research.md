# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5424.c

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5424.c`
- Purpose: TLMM driver data for IPQ5424, covering 50 GPIOs with SPI/I2C/UART, multiple PCIe ports, audio, MAC/MDIO/MDC, PTA/WCI/WSI, and QDSS debug routing.
- Important symbols/configuration: `enum ipq5424_functions` uses some uppercase-like mux names (`PTA0_0`, `PTA10`, `PTA11`) that must match `MSM_PIN_FUNCTION()` and `PINGROUP()` token pasting exactly; `ipq5424_groups[]` contains intentional empty slots for several GPIO numbers; `ipq5424_pinctrl.ngpios = 50`.
- Dependencies/integration: standard Qualcomm MSM pinctrl stack via `pinctrl-msm.h` and `msm_pinctrl_probe()`, compatible `qcom,ipq5424-tlmm`.
- Risks: this file has many “near-duplicate” names (`spi1`, `spi10`, `spi11`, `PTA10`, `PTA11`) that are easy to confuse during maintenance. Repeated group entries for `audio_pri0`, `audio_pri1`, `audio_sec0`, `audio_sec1` are another consistency hazard.
- Study notes: compared with IPQ5332, this SoC is slightly more PCIe-heavy and more compact; empty `PINGROUP()` entries preserve GPIO numbering rather than implying missing pins in the descriptor array.
