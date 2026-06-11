# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm4450.c

Source group: `group-003032-76ebea2cb16c`
Grouped report: `Docs/researches/groups/group-003032-76ebea2cb16c_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm4450.c`
- Purpose: SM4450 TLMM description with 136 regular GPIO pins plus `UFS_RESET` and two SDC buses, exposed under `qcom,sm4450-tlmm`.
- Important symbols/configuration: `PINGROUP` includes `egpio_enable`/`egpio_present`; `UFS_RESET` and `SDC_QDSD_PINGROUP` describe the nonstandard pins; `sm4450_pdc_map` provides wakeirq routing; `sm4450_tlmm` sets `ngpios = 137`, so `UFS_RESET` is counted as GPIO-capable.
- Dependencies/integration: standard `pinctrl-msm.h` pipeline via `msm_pinctrl_probe`; OF match/driver registration are direct and do not use match data indirection.
- Risks: `QUP_I3C(...)` is defined but not used in the visible file, while I3C-related mux names (`ibi_i3c_qup0`, `ibi_i3c_qup1`) do appear; if special I3C electrical/programming state is required, it is not represented here; otherwise the usual table-maintenance risks apply, especially for wakeirq entries and `phase_flag` fan-out.
- Study notes: this file mixes camera (`cci_*`, `cam_mclk`), display sync, QUP, USB test, nav, and debug functions in a relatively compact mux list; the per-pin `PINGROUP` rows are the fastest way to see actual alternates because the standalone `*_groups[]` arrays are broad and repetitive.
