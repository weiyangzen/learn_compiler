# Research: sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-videocc.h

Source group: `group-003725-e4d62940accc`
Grouped report: `Docs/researches/groups/group-003725-e4d62940accc_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,kaanapali-videocc.h`
- Kaanapali VIDEO_CC binding for MVS0 family clocks, VPP sub-block clocks, PLL0-3, sleep/XO, several GDSCs, and reset/ARES resources.
- The file models multiple video sub-engines explicitly, not just one codec clock. Risk is confusing `MVS0`, `MVS0A`, `MVS0B`, `MVS0C`, and VPP0/1 resources when mapping DT nodes.
