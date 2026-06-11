# Research: sources/bpf-next/arch/arm64/boot/dts/amlogic/amlogic-t7-reset.h

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/amlogic/amlogic-t7-reset.h`
Purpose: much larger T7 reset binding table covering video, audio, PCIe, bridge/NIC, and pipeline resets across `RESET0`-`RESET6`. It integrates as DTS-facing reset IDs for a complex SoC, and the main risks are table maintenance errors and semantic confusion between similarly named bridge/pipeline resets.
