# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8450.c

Source group: `group-003034-883995f4ef4e`
Grouped report: `Docs/researches/groups/group-003034-883995f4ef4e_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8450.c`
- Purpose: Qualcomm TLMM pinctrl description for `qcom,sm8450-tlmm`; this is mostly SoC data plumbing into the generic MSM pinctrl core via `msm_pinctrl_probe()`.
- Important symbols: `PINGROUP`, `SDC_QDSD_PINGROUP`, and `UFS_RESET` synthesize `struct msm_pingroup` entries; `sm8450_pins` defines 214 pins with GPIOs `0..209` plus `UFS_RESET` and SDC2 pins; `sm8450_groups` is the authoritative mux table.
- Configuration/data model: `REG_SIZE` is `0x1000`; normal GPIO groups use fixed bit positions for mux/pull/drive/OE/IRQ fields; `sm8450_tlmm` sets `.ngpios = 211`, `.egpio_func = 9`, and provides a PDC wake IRQ map through `sm8450_pdc_map`.
- Dependencies: relies on `pinctrl-msm.h` macros/types (`PINCTRL_PINGROUP`, `MSM_PIN_FUNCTION`, `MSM_GPIO_PIN_FUNCTION`, `msm_pinctrl_probe`) plus standard platform/of/module glue.
- Integration role: binds through `sm8450_tlmm_of_match`, registers as an `arch_initcall`, and exposes all mux options to DT consumers; SDC/UFS pins are modeled as special non-GPIO groups with custom register layouts.
- Risks: this file is almost entirely hand-maintained tables, so correctness depends on enum/group ordering staying aligned; visible data hygiene issue: `prng_rosc_groups` repeats `"gpio81"`, which is harmless to compile but suspicious for review.
- Study notes: the key reading path is `enum sm8450_functions` -> `*_groups[]` arrays -> `sm8450_functions[]` -> indexed `sm8450_groups[]`; dummy/blank groups are intentionally preserved to keep pin index == group index.
