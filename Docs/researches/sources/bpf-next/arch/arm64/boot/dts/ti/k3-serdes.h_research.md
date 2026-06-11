# Research: sources/bpf-next/arch/arm64/boot/dts/ti/k3-serdes.h

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/ti/k3-serdes.h`
Purpose: binding header for TI K3 SERDES lane mux selections. It names the numeric mux values for each lane/function combination across several SoCs.

Important symbols/configuration: grouped by SoC (`J721E`, `J7200`, `AM64`, `J721S2`, `J784S4`, `J722S`), then by SERDES instance/lane with enumerated routing options such as PCIe, USB, eDP, QSGMII, SGMII, or unused IP slots. Integration role is DT readability and stable numeric mapping for SERDES mux properties.

Risks/study notes: values are local to a specific lane, not global feature enums; `0x1` can mean entirely different functions on different lanes. The abundant `IP*_UNUSED` symbols make it clearer which mux settings intentionally disconnect a path, which is useful in board bring-up and power/peripheral conflict analysis.
