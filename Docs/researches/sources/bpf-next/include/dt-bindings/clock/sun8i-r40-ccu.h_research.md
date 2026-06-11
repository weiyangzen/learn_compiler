# Research: sources/bpf-next/include/dt-bindings/clock/sun8i-r40-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun8i-r40-ccu.h`
Purpose: Allwinner R40 main CCU binding. Important symbols: extensive bus gates including SATA, dual HDMI/TVE/TVD/TCON paths, many UART/I2C lines, module clocks, DRAM gates, display/media outputs, and external outputs `CLK_OUTA/B`. Dependencies/integration: used by R40 CCU driver and DTS. Risks/study: multiple similarly named HDMI/TV/CSI/TCON clocks represent separate top/bus/output layers; careful pairing is required when reading DTS.
