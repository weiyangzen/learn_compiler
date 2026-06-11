# Research: sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8974.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,gcc-msm8974.h`
Purpose: MSM8974 GCC binding with a very large set of PLL/source/branch clocks and one USB HS/HSIC GDSC. Important groups include BLSP1/2, CE, QDSS, BIMC/DDR, SDCC, USB/UFS/SATA, RPM/SPMI, PCIE, and many sleep-enable variants at the end. Integration: broad SoC-wide ABI for nearly every subsystem clock consumer. Risk/study note: the `_SLEEP_ENA` entries are easy to misread as ordinary clocks; they likely represent special clock-source enable controls rather than branches usable by generic consumers.
