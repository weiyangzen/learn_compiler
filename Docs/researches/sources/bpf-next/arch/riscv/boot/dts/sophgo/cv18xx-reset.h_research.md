# Research: sources/bpf-next/arch/riscv/boot/dts/sophgo/cv18xx-reset.h

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/boot/dts/sophgo/cv18xx-reset.h`
Purpose: DT binding-style reset ID constants for Sophgo CV18xx-family blocks.

Important symbols/configuration: sequential `RST_*` IDs for media, I/O, timers, watchdogs, CPU cores/systems, including high-numbered `AUTOCLEAR_*` and CPU reset entries.

Dependencies/integration: intended for DTS/DTSI reset controller references; naming suggests stable binding contract.

Risks: numeric IDs are ABI-like for DT consumers; renumbering would break bindings. Guard macro lacks trailing `_H`, but still prevents double inclusion.

Study notes: split between peripheral resets (<~100) and CPU/system reset domains (256+ and 288+).
