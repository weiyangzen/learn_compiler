# Research: sources/bpf-next/drivers/net/can/rcar/Kconfig

Source group: `group-002357-5457e27aad08`
Grouped report: `Docs/researches/groups/group-002357-5457e27aad08_research.md`

## `sources/bpf-next/drivers/net/can/rcar/Kconfig`
Purpose: Kconfig entries for Renesas R-Car/RZ-G classic CAN and CAN FD drivers. Important configuration points: both are `tristate`, depend on Renesas arch or `COMPILE_TEST`, and the CAN FD help text explicitly says the driver uses CAN FD-only mode. Integration role: only build metadata is visible here; no implementation is present in this work item. Study note: treat this as scope context only, not behavioral evidence.
