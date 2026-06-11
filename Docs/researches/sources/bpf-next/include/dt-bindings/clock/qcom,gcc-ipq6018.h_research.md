# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq6018.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-ipq6018.h`
Purpose: IPQ6018 GCC binding with extensive NSS, UBI, UNIPHY, USB, BLSP, QDSS, ADSS, WCSS, LPASS, and storage clock coverage. Important symbols span source clocks, branch clocks, and a smaller set of specialty clocks like `GCC_SDCC1_ICE_CORE_CLK` and many WCSS/Q6 debug clocks. Integration role: central clock ABI for router-class SoC blocks. Risk/study note: networking and accelerator clocks dominate; the file interleaves functional families heavily, so grouping by prefix is the easiest way to study it.
