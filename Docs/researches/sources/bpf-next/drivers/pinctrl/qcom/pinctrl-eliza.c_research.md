# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-eliza.c

Source group: `group-003025-5bb0be1cb435`
Grouped report: `Docs/researches/groups/group-003025-5bb0be1cb435_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-eliza.c`
- Purpose: Newer Qualcomm TLMM driver for Eliza. It models 185 GPIO-numbered pads plus a dedicated `UFS_RESET` pad, supports egpio mode, wake IRQ mapping, and a large modern mux set.
- Important symbols/configuration: `REG_SIZE` is `0x1000`. `PINGROUP()` provides 12 function slots including `msm_mux_gpio` and `msm_mux_egpio`, plus wakeup-related interrupt bits (`intr_wakeup_present_bit = 6`, `intr_wakeup_enable_bit = 7`). Special pad helpers are `SDC_QDSD_PINGROUP()` and `UFS_RESET()`. `eliza_pdc_map[]` maps GPIOs to PDC wake IRQs. `eliza_tlmm.egpio_func = 11`.
- Dependencies: Linux module / OF / platform code plus `pinctrl-msm.h` shared TLMM definitions and `msm_pinctrl_probe()`.
- Integration role: Binds to `qcom,eliza-tlmm`; `eliza_tlmm` is the complete SoC description passed to the common TLMM driver.
- Risks: The file explicitly keeps dummy groups to preserve pin index alignment; that means the pin namespace is dense but not every numbered pin is requestable. Many function group arrays include repeated entries or multiple alternative locations, which may be intentional but makes data review error-prone. Wake IRQ correctness depends entirely on `eliza_pdc_map[]`.
- Study notes: The key Eliza-specific features are `egpio`, dummy pin groups, and wake IRQ mapping. For review, compare `gpio_groups[]` against the indexed `eliza_groups[]` comment: some pin numbers exist only as placeholders, while real routing is defined in the indexed `PINGROUP(...)` table.
