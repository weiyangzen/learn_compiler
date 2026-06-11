# Research: sources/bpf-next/include/dt-bindings/clock/qcom,ipq9574-nsscc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,ipq9574-nsscc.h`
- Large IPQ9574 NSS_CC ABI with CE/CLC/crypto/HAQ/IMEM, PPE, UBI32 cores and buses, per-port MAC/RX/TX clocks for ports 1-6, and XGMAC0-5 PTP references.
- This file is central for network datapath DT descriptions. The obvious risk is confusion between UBI source/div/core/bus clocks, which form several parallel index families.
