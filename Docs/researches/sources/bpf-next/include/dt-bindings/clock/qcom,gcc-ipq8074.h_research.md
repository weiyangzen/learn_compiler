# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq8074.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq8074.h`
Purpose: IPQ8074 GCC binding for BLSP, PCIe, USB, SDCC, NSS/UBI/UNIPHY, crypto, GP clocks, plus a very large reset namespace and two USB GDSCs. Integration: important for networking SoC bring-up because many NSS, port RX/TX, MAC, and UNIPHY clocks are global-controller provided. Risk/study note: reset IDs include both BCRs and finer-grained ARES/clamp controls, so not all reset constants imply full peripheral reset semantics.
