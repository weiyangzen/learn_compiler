# Research: sources/bpf-next/net/ncsi/Kconfig

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/ncsi/Kconfig`
- Purpose: build-time configuration for NCSI support and two optional OEM command features.
- Important symbols/configuration: `NET_NCSI` base bool depending on `INET`; optional `NCSI_OEM_CMD_GET_MAC`; optional `NCSI_OEM_CMD_KEEP_PHY`.
- Dependencies/config: both optional knobs depend on `NET_NCSI`; no tristate here, so the subsystem is built in/out as a boolean.
- Integration role: gates whether the `net/ncsi` objects are built and whether OEM MAC retrieval / Intel keep-PHY flows are compiled into management logic.
- Risks: feature behavior in `ncsi-manage.c` is compile-time conditional via `IS_ENABLED(...)`; turning these on changes probing/config state-machine paths.
- Study notes: read this together with `ncsi-manage.c` state transitions for probe/config flows guarded by these options.
