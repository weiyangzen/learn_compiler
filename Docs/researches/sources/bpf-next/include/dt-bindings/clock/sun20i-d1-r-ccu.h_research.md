# Research: sources/bpf-next/include/dt-bindings/clock/sun20i-d1-r-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun20i-d1-r-ccu.h`
Purpose: reduced “R” CCU namespace for the D1 always-on domain. Important symbols: `CLK_R_AHB`, timer/TWD/PPU/IR/RTC/CPUCFG bus clocks. Dependencies/integration: separate provider from the main CCU, typically for low-power peripherals. Risks/study: sparse numbering with a gap at `1` is intentional; do not normalize it.
