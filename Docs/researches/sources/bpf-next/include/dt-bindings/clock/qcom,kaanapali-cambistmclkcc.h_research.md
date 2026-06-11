# Research: sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-cambistmclkcc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-cambistmclkcc.h`
- Camera BIST MCLK controller binding for Kaanapali, defining debug/test clocks, eight MCLK outputs, one PLL, and a sleep clock.
- This is a narrow subsystem provider likely used for test/bist camera clocking rather than the main camera fabric. Risks are low, but MCLK0-7 symmetry makes instance mixups easy.
