# Research: sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sc8280xp.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,dispcc-sc8280xp.h`
Purpose: large SC8280XP DISP_CC binding for multi-output display. It defines three PLLs and many DPTX0-3, dual-byte, dual-esc, dual-pclk, and `MDP1`/`ROT1` clocks, plus two GDSCs and two resets. Integration: supports a multi-DisplayPort/eDP capable MDSS topology via one flat binding namespace. Risk/study note: this is one of the denser display ABI headers; pay attention to duplicated per-link patterns and the extra `MDSS_INT2_GDSC`.
