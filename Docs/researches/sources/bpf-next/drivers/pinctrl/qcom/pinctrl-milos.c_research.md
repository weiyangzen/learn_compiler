# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-milos.c

Source group: `group-003027-74ce58da5754`
Grouped report: `Docs/researches/groups/group-003027-74ce58da5754_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-milos.c`
- Full TLMM description for the Milos SoC. It covers 167 GPIO-style pads, one `UFS_RESET` pad, and three dedicated SDC2 pads, then plugs them into the generic Qualcomm TLMM backend.
- `PINGROUP()` is richer than older SoCs: besides standard mux/pull/drive/IRQ fields, it programs `i2c_pull_bit`, eGPIO ownership bits (`egpio_enable`, `egpio_present`), and wakeup routing bits. `UFS_RESET()` and `SDC_QDSD_PINGROUP()` define special non-mux pads.
- Core declarative objects are `enum milos_functions`, many `*_groups[]` arrays, `milos_functions[]`, `milos_groups[]`, and `milos_pdc_map[]`. `milos_tlmm` sets `.ngpios = 168`, `.wakeirq_map`, and `.egpio_func = 11`, which the generic backend uses for wake IRQ delegation and eGPIO ownership semantics.
- Integration role: OF match `"qcom,milos-tlmm"`, platform probe wrapper, and no custom runtime logic beyond the generic backend. The designated-index `milos_groups[]` table deliberately keeps group indices aligned with pin indices, including dummy entries.
- Risks are concentrated in table correctness: huge mux maps, dummy groups, special non-GPIO pads, and an extensive wakeirq map all need to exactly match hardware. Study note: this is the best example in the set of a modern TLMM description exercising wake IRQs and eGPIO support.
