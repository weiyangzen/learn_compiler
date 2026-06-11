# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sa8775p.c

Source group: `group-003030-e855f51864d9`
Grouped report: `Docs/researches/groups/group-003030-e855f51864d9_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sa8775p.c`
- Purpose: Qualcomm SA8775P TLMM driver with DT matching, wakeirq mapping, and explicit eGPIO support.
- Important symbols/configuration:
  - `PINGROUP` includes `egpio_enable`, `egpio_present`, and `intr_target_width = 4`, which is a notable register-layout difference from simpler Qualcomm variants.
  - `qcs`-style helper macros also define dedicated `UFS_RESET` and `SDC1_*` pins.
  - `sa8775p_pins` covers GPIOs `0..148`, then `UFS_RESET` and SDC pins; `ngpios = 150`.
  - `sa8775p_pinctrl.egpio_func = 9` means eGPIO is encoded in the last mux slot for groups that expose it.
  - `sa8775p_pdc_map[]` wires a large subset of GPIOs to wake IRQs.
- Dependencies: shared `pinctrl-msm` core, DT match `qcom,sa8775p-tlmm`.
- Integration role: provides the authoritative mux map for SA8775P DT pinctrl states, including special-purpose display, Ethernet, QUP, audio, and eGPIO wiring.
- Risks:
  - Hand-authored tables contain visible duplicates that may be positional rather than semantic, e.g. `qup1_se6_groups[] = { "gpio56", "gpio56", "gpio57", "gpio57" }` and `tb_trig_groups[] = { "gpio17", "gpio17" }`; these deserve careful review when changing function macros.
  - The file defines `QUP_I3C` offsets but does not use them in the shown code.
  - eGPIO support depends on the function-slot numbering staying in sync with `egpio_func = 9`; edits to `PINGROUP` ordering would be high risk.
- Study notes: compared with `qdu1000.c`, this file shows a newer Qualcomm TLMM variant with richer interrupt target encoding and explicit eGPIO plumbing.
