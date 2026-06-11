# Research: sources/bpf-next/include/dt-bindings/clock/qcom,qca8k-nsscc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,qca8k-nsscc.h`
Purpose: NSS/switch clock binding for a QCA8K-class networking subsystem. Symbols cover switch core, AHB/APB bridge, TLMM/MDIO, system clocks, and dense per-MAC TX/RX/SERDES/GEPHY/XGMII clock trees for ports 0-5. Risk is primarily semantic: many port-specific clocks differ only by lane/direction/media, and incorrect DTS selection would misclock a MAC path without obvious compile-time failure.
