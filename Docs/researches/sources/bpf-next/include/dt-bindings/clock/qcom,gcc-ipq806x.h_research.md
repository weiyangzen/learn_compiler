# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq806x.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq806x.h`
Purpose: older IPQ806x GCC binding with a massive flat list of fabric, GSBI, USB, SATA, GMAC, UBI32, PLL, and debug clocks. Integration: DTS consumers and GCC driver tables use these IDs directly with little namespace segmentation. Risk/study note: this style predates the more structured modern headers, so many symbols are fabric-internal clocks; treating every ID as a consumer-facing peripheral clock would be misleading.
