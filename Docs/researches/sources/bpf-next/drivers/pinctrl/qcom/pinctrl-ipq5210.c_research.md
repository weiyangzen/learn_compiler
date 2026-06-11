# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5210.c

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq5210.c`
- Purpose: TLMM pinctrl description for IPQ5210 with 54 GPIOs and a broad mux set spanning QUP serial engines, PON/GPN optics pins, PCIe, audio clocks, QDSS, PWM, and SD/QSPI.
- Important symbols/configuration: `PINGROUP()` matches the same `REG_SIZE 0x1000` TLMM layout as other recent Qualcomm drivers; `enum ipq5210_functions` defines a large mux namespace including `qup_se*`, `pon_*`, `gpn_*`, `qrng_rosc*`; `ipq5210_groups[]` uses designated indices `[0] ... [53]`, making group ID equal to GPIO number.
- Dependencies/integration: uses `pinctrl-msm.h` and `msm_pinctrl_probe()`. Bound through `qcom,ipq5210-tlmm`; module is a plain platform driver initialized at arch init.
- Risks: heavy pin sharing between storage (`sdc_*`, `qspi_*`), QUP, QDSS, LEDs, and optical/PHY signals means small table mistakes can silently reroute board-critical signals. Empty group entries (`[24]`, `[25]`, `[29]`, `[32]`) look intentional but are easy to break if IDs are compacted.
- Study notes: compared with older IPQ parts this one is more QUP-centric and optics-oriented; the repeated `*_mclk_in/out*` pairs show the driver models input/output clock roles as separate mux functions even when they share one pin.
