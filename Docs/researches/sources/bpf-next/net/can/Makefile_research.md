# Research: sources/bpf-next/net/can/Makefile

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/can/Makefile`
Purpose: maps CAN Kconfig options to the core PF_CAN object and protocol modules.

Important symbols/configuration: `can-y := af_can.o` defines the core; optional pieces are `proc.o`, `raw.o`, `bcm.o`, `gw.o`, `isotp.o`, and the `j1939/` subdirectory.

Dependencies and integration: directly reflects the Kconfig toggles and determines which protocol implementations become separate modules (`can-raw`, `can-bcm`, `can-gw`, `can-isotp`) or get linked into the core.

Risks: little logic here; the main value is identifying compilation units and module names.

Study notes: useful as a quick map from protocol symbol to object/module for later code navigation.
