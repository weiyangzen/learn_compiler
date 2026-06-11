# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcs8300.c

Source group: `group-003030-e855f51864d9`
Grouped report: `Docs/researches/groups/group-003030-e855f51864d9_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-qcs8300.c`
- Purpose: Qualcomm QCS8300 TLMM pinctrl driver. It is mostly static SoC description data for `pinctrl-msm`, plus a minimal OF platform-driver wrapper for `qcom,qcs8300-tlmm`.
- Important symbols/configuration:
  - `PINGROUP`, `SDC_QDSD_PINGROUP`, `UFS_RESET` stamp out `struct msm_pingroup` entries with register layout and bit positions.
  - `qcs8300_pins` defines GPIOs `0..132` plus dedicated `UFS_RESET` and `SDC1_*` pins.
  - `enum qcs8300_functions`, `*_groups[]`, and `qcs8300_functions[]` encode mux function namespace and function-to-group membership.
  - `qcs8300_groups[]` is the main per-pin mux table; `qcs8300_pdc_map[]` maps GPIOs to wake IRQ lines.
  - `qcs8300_pinctrl.egpio_func = 11` means the 12th function slot in `PINGROUP` is treated as eGPIO mode.
- Dependencies: relies on `pinctrl-msm.h` macros/types and `msm_pinctrl_probe()`. Uses DT match only; no ACPI path here.
- Integration role: this file contributes the ABI-like SoC pin database that consumers reference from DT pinctrl states. The platform driver just hands the tables to the common Qualcomm pinctrl core.
- Risks:
  - Large hand-maintained tables are easy to desynchronize; `ngpios = 134` is notable because visible normal GPIO descriptors run `0..132`, so the off-by-one semantics must match common-core expectations.
  - Several group lists visibly repeat pins (`qup0_se7_groups`, `qup1_se3_groups`, `qup1_se7_groups`, `tb_trig_groups`-style duplicates elsewhere in this family). That may be intentional positional encoding, but it is fragile.
  - `QUP_I3C` and related offsets are defined but unused in the shown file, suggesting either pending support or leftover scaffolding.
- Study notes: compare this against other recent Qualcomm TLMM drivers to understand recurring register fields (`mux_bit`, `pull_bit`, interrupt bits) and SoC-specific deviations such as `intr_target_kpss_val = 3` and eGPIO handling.
