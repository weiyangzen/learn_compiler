# Research: sources/bpf-next/include/dt-bindings/clock/qcom,qdu1000-ecpricc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,qdu1000-ecpricc.h`
Purpose: dedicated ECPRI clock-controller binding for QDU1000. It exports a very large, domain-specific set of PLL, ECPRI, ORAN, DMA/NOC, 100G Ethernet front-haul/c2c/debug MAC/MACSEC/HM FIFO clocks and reset IDs, indicating specialized telecom datapath hardware. Main study point is structural: clocks are grouped by functional pipeline, and misidentifying FH/C2C/DBG or lane-specific PHY clocks would be easy.
