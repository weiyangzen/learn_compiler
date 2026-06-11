# Research: sources/bpf-next/net/bridge/br_private_stp.h

Source group: `group-004040-5d0ac8624c15`
Grouped report: `Docs/researches/groups/group-004040-5d0ac8624c15_research.md`

## `sources/bpf-next/net/bridge/br_private_stp.h`
- Purpose: STP-private constants, BPDU representation, and internal STP function declarations.
- Important symbols/config: timer/path bounds (`BR_MIN_*`, `BR_MAX_*`, `BR_MIN_PATH_COST`, `BR_MAX_PATH_COST`), `struct br_config_bpdu`, and `br_is_designated_port()`.
- Dependencies/integration/risk notes: consumed throughout `br_stp*.c` and in netlink/sysfs reporting. The code relies on raw `memcmp()` over `bridge_id` layout for ordering decisions, so the structure layout itself is part of the logic.
