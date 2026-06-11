# Research: sources/bpf-next/include/dt-bindings/power/qcom-rpmpd.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/qcom-rpmpd.h`
Purpose: Qualcomm legacy RPM SMD power-domain binding constants and performance levels. Important symbols: generic `RPMPD_*`, numerous SoC-specific aliases or custom layouts, inclusion of `qcom,rpmhpd.h`, and `RPM_SMD_LEVEL_*` values. Dependencies: includes `qcom,rpmhpd.h` for shared naming context. Integration: DTS uses this for older RPM-managed power domains and allowed performance corners. Risks/study: some SoCs use direct aliases to generic values while others define their own numbering; the mixed model is deliberate ABI baggage.
