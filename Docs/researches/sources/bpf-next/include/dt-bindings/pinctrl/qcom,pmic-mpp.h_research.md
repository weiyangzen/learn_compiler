# Research: sources/bpf-next/include/dt-bindings/pinctrl/qcom,pmic-mpp.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/qcom,pmic-mpp.h`
Purpose: Qualcomm PMIC MPP binding constants for power-source levels, analog mux routes, analog-output levels, and function strings. Important symbols: per-PMIC `PMxxxx_MPP_*` level enums, `PMIC_MPP_AMUX_ROUTE_*`, `PMIC_MPP_AOUT_LVL_*`, and `PMIC_MPP_FUNC_*`. Dependencies: none. Integration: DTS uses these values to configure MPP pins across multiple PMIC generations. Risks/study: per-chip level encodings differ materially, so reuse only within the correct PMIC family; analog-route constants are part of the DT ABI too.
