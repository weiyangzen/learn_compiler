# Research: sources/bpf-next/include/dt-bindings/clock/bcm281xx.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/bcm281xx.h`
Purpose: BCM281xx family CCU binding constants. Important symbols: family-wide CCU compatible strings, per-CCU clock IDs for root/aon/hub/master/slave, and `*_CLOCK_COUNT` sentinels. Dependencies/integration: used both to identify CCU nodes and to index clocks exported by each CCU. Risks/study notes: comments explain the legacy `bcm11351` compatible naming; like BCM21664, each CCU is a separate namespace.
