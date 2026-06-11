# Research: sources/bpf-next/include/dt-bindings/clock/mt7621-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt7621-clk.h`
Purpose: MT7621 router SoC clock IDs covering root frequencies and peripheral clocks. Important symbols include base rates (`MT7621_CLK_50M`..`270M`) and peripheral gates (`HSDMA`, `FE`, `PCIE*`, `CRYPTO`, `SHXC`), ending at `MT7621_CLK_MAX`.
Dependencies/integration: likely one provider offering both fixed-rate roots and gateable peripherals. Risks/study notes: this is a flat namespace with no provider subdivision, so the driver likely exposes a single array indexed exactly by these constants.
