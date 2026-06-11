# Research: sources/bpf-next/include/dt-bindings/reset/qcom,ipq9574-nsscc.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/qcom,ipq9574-nsscc.h`
Purpose: IPQ9574 NSSCC reset/areset IDs for EDMA, CE, crypto, PPE, HAQ, UBI cores, per-port MAC/RX/TX, UNIPHY lanes, and partial/full resets. Important symbols include clamp-enable-like UBI controls and many duplicated pattern families per port/core. Dependencies/integration: bound to the NSSCC reset provider, not GCC. Risks/study notes: several macros are infrastructure controls rather than simple device resets; the six-port pattern makes off-by-one port mistakes plausible.
