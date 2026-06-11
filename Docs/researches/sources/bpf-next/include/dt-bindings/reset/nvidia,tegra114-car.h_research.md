# Research: sources/bpf-next/include/dt-bindings/reset/nvidia,tegra114-car.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/nvidia,tegra114-car.h`
Purpose: Minimal Tegra114 CAR binding exposing one reset line. Important symbols are the helper macro `TEGRA114_RESET(x)` and `TEGRA114_RST_DFLL_DVCO`. Dependencies/integration: DT consumers use the computed CAR reset index expected by the Tegra CAR driver. Risks/study notes: the encoded index formula bakes register-bank layout into the ABI; changing it would break consumers even though only one exported reset exists here.
