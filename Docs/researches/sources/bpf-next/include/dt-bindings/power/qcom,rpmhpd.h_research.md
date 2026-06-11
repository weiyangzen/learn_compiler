# Research: sources/bpf-next/include/dt-bindings/power/qcom,rpmhpd.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/qcom,rpmhpd.h`
Purpose: Qualcomm RPMh power-domain binding constants for generic and platform-specific domain IDs plus performance levels. Important symbols: generic `RPMHPD_*`, many SoC-local aliases, and regulator-like performance levels from retention to super turbo. Dependencies: none. Integration: DTS power-domain specifiers and corner/performance properties both rely on this header. Risks/study: it mixes domain indices and performance-level constants in one ABI header, and many platform sections intentionally alias the generic IDs.
