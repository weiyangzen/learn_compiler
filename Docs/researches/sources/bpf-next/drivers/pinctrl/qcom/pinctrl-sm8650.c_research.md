# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8650.c

Source group: `group-003034-883995f4ef4e`
Grouped report: `Docs/researches/groups/group-003034-883995f4ef4e_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8650.c`
- Purpose: TLMM description for `qcom,sm8650-tlmm`; it extends the MSM pattern further with more mux slots, more explicit wakeup bits, and broader `egpio` usage.
- Important symbols: `PINGROUP` now accepts 10 alternate functions plus GPIO and sets `.nfuncs = 11`; it also adds `.intr_wakeup_present_bit = 6`, `.intr_wakeup_enable_bit = 7`, and moves `.intr_target_bit` to `8`; `UFS_RESET` now takes separate control and IO offsets.
- Configuration/data model: `sm8650_tlmm` exposes `.ngpios = 211`, `.egpio_func = 10`, and a large `sm8650_pdc_map`; `egpio_groups` includes both low pins `0..7` and high pins `165..209`, unlike earlier SoCs where egpio was mostly high GPIOs.
- Dependencies: same `pinctrl-msm.h` dependency chain, with all runtime behavior delegated to the generic MSM pinctrl driver.
- Integration role: defines the DT-facing mux ABI for SM8650, including new functions like `do_not`, `gnss_adc*`, split `qlink_big_*`/`qlink_little_*`, and adjusted interrupt register semantics.
- Risks: visible data oddities suggest review targets: `qup2_se5_groups` repeats `"gpio23"`, `nav_gpio0_groups` and `nav_gpio3_groups` both use `"gpio154"`, and the widened egpio exposure raises the cost of a wrong `egpio_func` index. These may be intentional, but they are worth cross-checking against hardware tables.
- Study notes: this file is a good reference for evolutionary changes in Qualcomm TLMM bindings: more mux fan-out per pin, wakeup-specific interrupt bits, and greater mixing of test/debug, serial-engine, and secondary GPIO modes.
