# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v2.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-com-v2.h`
Purpose: exhaustive V2 QSERDES COM register map for the common PLL/clocking block. Important symbols span SSC generation, post-dividers, PLL enable/IVCO, lock comparator programming per mode, charge-pump and RC/CC controls, fractional divider start values, VCO tune bounds/timers, reset state machine, debug buses, and common status. Dependency/integration role: central dependency for any V2 lane/PCS code because COM programming establishes the shared reference clock and PLL behavior. Risks/study notes: many registers are mode-indexed (`MODE0/1`), so table selection must match link speed/protocol mode exactly.
