# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8976.c

Source group: `group-003028-5960ea8efdd2`
Grouped report: `Docs/researches/groups/group-003028-5960ea8efdd2_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm8976.c`
- Purpose: pinctrl/TLMM database for `msm8976`, again using the modern Qualcomm shared-core pattern.
- Important symbols: `REG_BASE`/`REG_SIZE` feed the `PINGROUP` macro, making register addresses `REG_BASE + REG_SIZE * id`; `msm8976_pins` defines 145 GPIOs plus SDC1/SDC2/QDSD pads; `msm8976_pinctrl.ngpios = 145`.
- Function/model tables: `enum msm8976_functions` is smaller and more targeted than `msm8953`, covering BLSP, CCI, audio, WCSS, QDSS, WSA, SD, UIM, and modem-related muxes. The `_groups[]` arrays show several functions anchored on high GPIO numbers (`134+`) for BLSP5 and secondary MI2S blocks.
- Dependencies: shared `pinctrl-msm.h`; Linux module/OF/platform scaffolding; OF compatible `"qcom,msm8976-pinctrl"`.
- Integration role: `msm8976_groups[]` provides the per-pin mux option order, while the common core consumes pull/drive/mux/IRQ bit positions defined by the macros.
- Risks/study notes: this file uses the common “dummy” `NA` slot heavily, and several debug/audio signals share pins with WCSS or SDC3 (`gpio39-46`, `116-126`). There are also multiple similarly named SPI blocks (`blsp_spi5`, `blsp1_spi`, `blsp3_spi`, `blsp_spi8`), so following the exact group arrays matters.
