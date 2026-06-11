# Research: sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-dispcc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-dispcc.h`
- Kaanapali DISP_CC binding for MDSS AHB/byte/ESC/PCLK/VSYNC/MDP clocks, four DPTX instances with crypto/link/pixel clocks, PLL0-2, power domains, and resets.
- It is the display-side equivalent of CAM_CC: a flat ABI lookup table for a dedicated clock controller. Risks are repeated DPTX instance blocks and the extra “crypto” clocks per link.
