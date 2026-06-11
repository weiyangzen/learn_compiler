# Research: sources/bpf-next/include/dt-bindings/clock/qcom,ipq5424-nsscc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq5424-nsscc.h`
- NSS_CC binding for IPQ5424 covering CE/EIP/PPE/NSSNOC and MAC/RX/TX clocks for ports 1-3 plus XGMAC PTP reference clocks.
- It is a subsystem-local ABI for the NSS clock controller. The main study trick is to separate core NSS clocks from per-port MAC/RX/TX div/source triplets.
