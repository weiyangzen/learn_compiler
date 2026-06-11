# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-x1e80100.c

Source group: `group-003035-af505b1c03a5`
Grouped report: `Docs/researches/groups/group-003035-af505b1c03a5_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-x1e80100.c`
Purpose: SoC data file for the Qualcomm X1E80100 TLMM controller. It declares every pin, group, mux function, wake-IRQ mapping, and the register layout consumed by the shared `pinctrl-msm` core.

Important symbols/configuration:
- `PINGROUP`, `SDC_QDSD_PINGROUP`, and `UFS_RESET` macros define the per-group register geometry and bit positions expected by `pinctrl-msm`.
- `x1e80100_pins[]` enumerates 242 descriptors: GPIOs `0..237` plus `UFS_RESET`, `SDC2_CLK`, `SDC2_CMD`, and `SDC2_DATA`.
- `enum x1e80100_functions`, the `*_groups[]` arrays, `x1e80100_functions[]`, and `x1e80100_groups[]` together define the mux database.
- `x1e80100_pdc_map[]` is the GPIO-to-PDC wake IRQ table.
- `x1e80100_pinctrl` passes all of the above to `msm_pinctrl_probe()` and sets `.egpio_func = 9`.

Dependencies/integration:
- Entirely data-driven on top of `pinctrl-msm.h`/`msm_pinctrl_probe()`.
- Bound via `"qcom,x1e80100-tlmm"` and registered early with `arch_initcall`.
- `ngpios = 239` means not every pin descriptor is a normal GPIO line; special-function-only pads are still present as groups.

Risks:
- The file is hand-maintained, very large, and index-sensitive; group ordering must stay aligned with pin numbers and function group lists.
- Wake IRQ support is intentionally disabled: `.nwakeirq_map = 0` with a TODO that enabling PDC currently breaks GPIO interrupts.
- A large number of groups are dummy `_` slots, so table-edit regressions are easy to introduce and hard to review mechanically.

Study notes:
- This is mostly declarative ABI for the generic Qualcomm TLMM core. The key thing to study is how `PINGROUP()` encodes register offsets/bit locations, not just the function names.
- Special groups (`UFS_RESET`, `SDC_QDSD_PINGROUP`) show how nonstandard pads are represented without full GPIO interrupt support.
