# Research: sources/bpf-next/net/devlink/Makefile

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/devlink/Makefile`
- Purpose: builds the devlink subsystem core and subfeatures.
- Important symbols/configuration: object list includes `core.o`, `netlink.o`, `dev.o`, `port.o`, `sb.o`, `dpipe.o`, `resource.o`, `param.o`, `region.o`, `health.o`, `trap.o`, `rate.o`, `linecard.o`, `sh_dev.o`, plus generated netlink code.
- Integration role: shows devlink is split into lifecycle/core, netlink transport, and feature modules.
- Risks/study notes: ordering hints matter conceptually: `core.o` and `netlink.o` underpin most of the exported surface.
