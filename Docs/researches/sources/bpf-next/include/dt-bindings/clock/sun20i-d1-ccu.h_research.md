# Research: sources/bpf-next/include/dt-bindings/clock/sun20i-d1-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun20i-d1-ccu.h`
Purpose: Allwinner D1 main CCU clock IDs for PLLs, CPU/bus fabric, media, DRAM, MMC, serial, audio, USB, display, CSI, DSP, RISC-V, fanout, and CAN. Important symbols: clear `CLK_BUS_*` and `CLK_MBUS_*` splits, plus separate functional clocks like `CLK_MMC0` or `CLK_TCON_LCD0`. Dependencies/integration: DT consumers and the D1 CCU driver share this flat namespace. Risks/study: bus gates, module clocks, and MBUS gates coexist; exact clock selection matters because many peripherals need both bus and functional clocks enabled.
