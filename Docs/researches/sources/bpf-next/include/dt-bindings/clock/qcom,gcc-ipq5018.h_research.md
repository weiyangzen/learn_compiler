# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq5018.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq5018.h`
Purpose: IPQ5018 GCC clock binding with PLL roots, BLSP, crypto, GMAC, LPASS/Q6, PCIe, QDSS, QPIC, SDCC, UBI, UNIPHY, USB, and WCSS-related clocks. Integration: this is a pure clock namespace in the provided content; no resets/GDSCs appear here. Risk/study note: networking-heavy clocks (`GMAC*`, `UNIPHY*`, `UBI0*`) dominate, so when studying drivers, match these IDs to NSS/ethernet data paths rather than generic peripheral logic.
