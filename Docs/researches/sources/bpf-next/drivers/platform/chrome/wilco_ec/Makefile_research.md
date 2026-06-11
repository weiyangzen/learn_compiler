# Research: sources/bpf-next/drivers/platform/chrome/wilco_ec/Makefile

Source group: `group-003072-b1e572f523f3`
Grouped report: `Docs/researches/groups/group-003072-b1e572f523f3_research.md`

## `sources/bpf-next/drivers/platform/chrome/wilco_ec/Makefile`
- Purpose: build wiring for Wilco EC modules.
- Important symbols/config: `wilco_ec.o` aggregates `core.o keyboard_leds.o mailbox.o properties.o sysfs.o`; separate modules are built for `wilco_ec_debugfs`, `wilco_ec_events`, and `wilco_ec_telem`.
- Dependencies/config: object selection matches the Kconfig symbols one-for-one.
- Integration role: shows the core module exports shared helpers while optional ABIs stay in separate loadable units.
- Risks: telemetry module name `wilco_ec_telem` differs from source file `telemetry.o`, so symbol/package naming matters when tracing build outputs.
- Study notes: useful for understanding what functions must be exported across module boundaries.
