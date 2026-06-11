# Research: sources/bpf-next/include/dt-bindings/reset/sun9i-a80-ccu.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun9i-a80-ccu.h`
Allwinner A80 CCU reset ID table for bus/peripheral resets. Important symbols are the linear `RST_BUS_*` assignments covering storage, display, audio, I2C, and UART blocks; it is self-contained and intended for DT nodes that reference reset lines by index. Main risk is ABI drift: the numbering is dense and platform-specific, so any reordering would break existing DTS users.
