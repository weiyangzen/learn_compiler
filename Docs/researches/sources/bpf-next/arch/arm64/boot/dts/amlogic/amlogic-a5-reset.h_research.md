# Research: sources/bpf-next/arch/arm64/boot/dts/amlogic/amlogic-a5-reset.h

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/amlogic/amlogic-a5-reset.h`
Purpose: A5-specific reset binding constants. Compared with A4 it exposes a different reset map (`DSPA`, `NNA`, `SPIFC`, `RTC`, `BRG_*` variants), so integration is SoC-specific DTS encoding and the main study note is that these numbers are ABI-like DT data and must stay stable.
