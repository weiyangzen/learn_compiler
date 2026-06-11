# Research: sources/bpf-next/include/dt-bindings/pinctrl/hisi.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/hisi.h`
Purpose: HiSilicon pinctrl constants for muxing, pulls, and drive strength. Important symbols: `MUX_M0..M7`, pull masks, several drive-strength families (`DRIVE1_*`, `DRIVE3_*`, `DRIVE6_*`, `DRIVE7_*`) and corresponding masks. Dependencies/integration: used by HiSilicon pinctrl DT bindings across SoC variants. Risks/study notes: different `DRIVE*` families clearly target different controller implementations, so mixing them on the wrong SoC would silently misprogram electrical settings.
