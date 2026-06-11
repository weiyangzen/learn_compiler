# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq9574.c

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq9574.c`
- Purpose: TLMM driver data for IPQ9574 with 65 GPIOs, focused on SD/QSPI, BLSP1-5, audio primary/secondary/PDM, PCIe0-3, QDSS trace/CTI, MAC/WCI/PTA/CXC, and limited debug/test muxes.
- Important symbols/configuration: `ipq9574_groups[]` uses the standard recent `PINGROUP()` layout; `ipq9574_reserved_gpios[] = { 59, -1 }` reserves GPIO59 for QFPROM LDO control; `ipq9574_pinctrl` publishes `.reserved_gpios` and `ngpios = 65`.
- Dependencies/integration: depends on the common Qualcomm MSM pinctrl core; compatible `qcom,ipq9574-tlmm`.
- Risks: clients must respect the reserved GPIO list or risk interfering with QFPROM/LDO behavior. Low GPIOs multiplex SD and QSPI; upper GPIOs multiplex audio, BLSP1 SPI, PTA, PRNG, and trace, so board DTS pinmux choices are dense and conflict-prone.
- Study notes: unlike most other IPQ files here, this one explicitly uses the `reserved_gpios` facility. It is also more compact in naming, using shared mux names like `pwm` and `pta` rather than many numbered variants.
