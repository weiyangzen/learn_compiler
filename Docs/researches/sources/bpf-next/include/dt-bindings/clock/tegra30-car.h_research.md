# Research: sources/bpf-next/include/dt-bindings/clock/tegra30-car.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/tegra30-car.h`
Purpose: Tegra30 CAR clock ID binding, structurally similar to Tegra20 but expanded to 130 bit-mapped clocks plus higher-level derived clocks. Important symbols include split/shared-bit spillovers (`UARTB`, `VFIR`, `SPDIF_*`, `VI*`, `FUSE*`, `CVE`, `TVO`), PLL families, sync clocks, audio mux clocks, and root/system clocks like `SCLK`, `CCLK_G`, `CCLK_LP`, `OSC`. Dependencies/integration: DT and CAR driver code use these values as a stable mapping from hardware register layout to Linux-visible clocks. Risks/study notes: several IDs have alias pairs (`CLK_M_DIV2`/`OSC_DIV2`, `CLK_M_DIV4`/`OSC_DIV4`), there is no `CLK_MAX`, and gaps/reserved slots should not be repurposed casually because the numbering is externally visible.
