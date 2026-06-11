# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8550.c

Source group: `group-003034-883995f4ef4e`
Grouped report: `Docs/researches/groups/group-003034-883995f4ef4e_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8550.c`
- Purpose: main TLMM description for `qcom,sm8550-tlmm`; structurally similar to SM8450 but with a different mux inventory and slightly richer register description.
- Important symbols: `PINGROUP` adds `.i2c_pull_bit = 13`; `sm8550_pins` again models GPIO `0..209` plus UFS/SDC2; `enum sm8550_functions` is much larger, adding `i2chub0_*`, mirrored QUP lanes, GNSS-related signals, and separate `coex_uart*_rx/tx`.
- Configuration/data model: `sm8550_tlmm` sets `.ngpios = 211`, `.egpio_func = 9`, and attaches `sm8550_pdc_map`; special groups for `UFS_RESET` and `SDC2_*` use dedicated register layouts instead of normal GPIO control bits.
- Dependencies: same MSM pinctrl core dependency pattern as SM8450 through `pinctrl-msm.h`; probe path is a thin wrapper around `msm_pinctrl_probe`.
- Integration role: exports the complete DT-visible mux matrix for SM8550 TLMM, including wake-capable GPIO-to-PDC routing and dummy placeholders to preserve index synchronization with pin descriptors.
- Risks: table maintenance is the real failure mode here; function arrays, group arrays, enum order, and `PINGROUP(... f1..f9 ...)` slots must stay synchronized. The many alternate QUP lane aliases (`qup2_se0_l*_mir*`) are particularly easy to miswire in later edits.
- Study notes: this file marks a transition toward more complex per-pin policy than SM8450: dedicated I2C pull control, more mirrored serial-engine routing, and more dummy groups in the 138+ range where pins exist but have limited mux choices.
