# Research: sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-pll.h

Source group: `group-002983-cd285c153a28`
Grouped report: `Docs/researches/groups/group-002983-cd285c153a28_research.md`

## `sources/bpf-next/drivers/phy/qualcomm/phy-qcom-qmp-qserdes-pll.h`
Purpose: standalone PLL register map for QMP V2 PCIe Gen3 ports, narrower than the COM headers and centered on PLL-specific controls. Important symbols cover SSC setup, clock enables, lock compare, charge-pump and RC/CC controls, divider fractions, integrator gains, VCO tune, clock select, HSCLK select, and core clock enable. Dependency/integration role: likely used by older PCIe-specific code paths that addressed a PLL sub-block directly instead of a broader COM block. Risks/study notes: nomenclature overlaps heavily with COM headers but offsets differ; consumers must know whether their block base is PLL or COM.
