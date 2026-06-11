# Research: sources/bpf-next/include/dt-bindings/clock/qcom,dsi-phy-28nm.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,dsi-phy-28nm.h`
Purpose: minimal binding for 28nm Qualcomm DSI PHY clocks. It exports just two IDs: `DSI_BYTE_PLL_CLK` and `DSI_PIXEL_PLL_CLK`, the two common outputs other display nodes consume. Integration: used where the DSI PHY is itself a clock provider rather than only a PHY block. Risk/study note: tiny ABI surface means any numbering change would immediately break panel/display consumers.
