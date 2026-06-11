# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sar2130p.c

Source group: `group-003030-e855f51864d9`
Grouped report: `Docs/researches/groups/group-003030-e855f51864d9_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sar2130p.c`
- Purpose: Qualcomm SAR2130P TLMM driver with DT registration and wakeirq mapping.
- Important symbols/configuration:
  - `PINGROUP` uses `intr_target_kpss_val = 4`, a notable SoC-specific choice versus the `3` seen in many peers.
  - `sar2130p_pins` defines GPIOs `0..155` plus `SDC1_*`; `ngpios = 156`.
  - The mux namespace is unusually granular: many separate `phase_flagN` and `qdss_gpioN` enumerants are used instead of a single shared function name.
  - `sar2130p_groups[]` mixes ordinary TLMM pins with many dummy groups and dedicated SDC entries.
  - `sar2130p_pdc_map[]` is large and important for suspend/wakeup behavior.
- Dependencies: `pinctrl-msm` shared driver and OF match `qcom,sar2130p-tlmm`.
- Integration role: feeds the common MSM pinctrl core with a dense SAR2130P-specific mux table used by DT consumers.
- Risks:
  - The split `phase_flag0..31` / `qdss_gpio0..15` namespace increases maintenance burden because group/function synchronization is harder than with shared function names.
  - Some group lists visibly repeat entries (`qdss_cti_groups` contains duplicated `"gpio38"` and `"gpio53"`), and `tsense_pwm1_groups`/`tsense_pwm2_groups` both map to `"gpio86"`.
  - The OF match entry includes `.data = &sar2130p_tlmm`, but the probe ignores match data and passes the same global table directly; harmless, but redundant.
- Study notes: this file is useful for understanding a pinctrl model where logical functions are exploded into many one-off mux IDs rather than one function shared across many groups.
