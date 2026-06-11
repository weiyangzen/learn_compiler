# Research: sources/bpf-next/include/dt-bindings/clock/microchip,pic32-clock.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/microchip,pic32-clock.h`
Purpose: PIC32 binding constants for oscillator, PLL, system, peripheral bus, and reference output clocks. Important symbols are simple ordered outputs like `POSCCLK`, `PLLCLK`, `PB1CLK`..`PB7CLK`, `REF1CLK`..`REF5CLK`, and `MAXCLKS`.
Dependencies/integration: suitable for a provider that exposes fixed output indices rather than many named gate registers. Risks/study notes: this is an output-index ABI, not a detailed gate tree; consumers should not infer topology from the numbering.
