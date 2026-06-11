# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq8064.c

Source group: `group-003026-7d71d7ea121a`
Grouped report: `Docs/researches/groups/group-003026-7d71d7ea121a_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-ipq8064.c`
- Purpose: older-generation IPQ8064 pinctrl driver with 69 GPIO groups plus dedicated SDC3 pins, using a legacy register layout and function namespace distinct from newer MSM TLMM drivers.
- Important symbols/configuration: `PINGROUP()` uses 0x10 register spacing and an explicit `intr_target_reg`; `SDC_PINGROUP()` creates non-GPIO pin groups for `sdc3_clk/cmd/data`; `enum ipq8064_functions` uses `IPQ_MUX_*` IDs with `IPQ_MUX_NA` placeholders; `NUM_GPIO_PINGROUPS` is 69 while total pins are 72 because pins 69-71 are fixed SDC3.
- Dependencies/integration: still plugs into `msm_pinctrl_probe()`, but via older `IPQ_PIN_FUNCTION()`/`IPQ_MUX_*` conventions from `pinctrl-msm.h`. Compatible string is `qcom,ipq8064-pinctrl`.
- Risks: this file does not follow the newer `REG_SIZE`-per-pin pattern, so copying data from later IPQ drivers would be wrong. `NA` placeholders are semantically important, and SDC3 groups are special-case descriptors with no muxing/interrupt support.
- Study notes: useful contrast case for ABI/register-layout evolution. It mixes networking-centric muxes (`rgmii2`, PCIe power/reset lines, NSS SPI) with older GSBI blocks and explicitly models non-GPIO SDC pins.
