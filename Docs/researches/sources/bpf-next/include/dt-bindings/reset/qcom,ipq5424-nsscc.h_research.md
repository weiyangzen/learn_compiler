# Research: sources/bpf-next/include/dt-bindings/reset/qcom,ipq5424-nsscc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,ipq5424-nsscc.h`
Purpose: IPQ5424 NSS clock/reset controller binding focused on PPE, NSSNOC, ports, UNIPHY lanes, and XGMAC PTP refs. Important symbols mix `*_BCR` and many `*_CLK_ARES` lane/clock-domain resets. Dependencies/integration: separate from GCC; DTS must target the NSSCC provider, not GCC. Risks/study notes: names refer heavily to clock/reset crossings; lane-specific RX/TX aresets are easy to misuse if port-to-UNIPHY topology is not understood.
