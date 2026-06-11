# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq6018.c

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq6018.c`
- Purpose: large IPQ6018 TLMM description with 80 GPIOs, covering QPIC NAND pins, multiple BLSP instances, LPASS audio/PCM/PDM wiring, PCIe, QDSS trace banks A/B, PTA/WCI, SD-card signals, and misc debug/test hooks.
- Important symbols/configuration: `PINGROUP()` follows the standard recent TLMM register model; `enum ipq6018_functions` is large and granular (`pwm00`..`pwm33`, `mac00`..`mac21`, `tx_swrm*`, `rx_swrm*`); `ipq6018_groups[]` maps every GPIO 0-79; `ipq6018_pinctrl.ngpios = 80`.
- Dependencies/integration: uses `pinctrl-msm.h` and `msm_pinctrl_probe()`, DT compatible `qcom,ipq6018-pinctrl`.
- Risks: GPIO0-17 are dominated by `qpic_pad`, so storage/debug/mac functions are tightly interleaved there; later GPIOs also multiplex BLSP and QDSS heavily. The function namespace is broad enough that rename or reorder mistakes would be hard to spot in review.
- Study notes: this file is a good example of Qualcomm’s high-fanout mux style on networking SoCs: early pins for flash/boot/debug, middle pins for audio/peripherals, late pins for ethernet/PTA/QDSS. It also shows the split between generic GPIO groups and fixed-function SDC/QPIC-style use without separate non-GPIO pingroups.
