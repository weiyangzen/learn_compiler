# Research: sources/bpf-next/drivers/net/wwan/iosm/Makefile

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/Makefile`
- Purpose: build composition for the Intel IOSM WWAN driver.
- Important symbols: `iosm-y` object list, `iosm-$(CONFIG_WWAN_DEBUGFS)` conditional debugfs/trace objects, `obj-$(CONFIG_IOSM) := iosm.o`.
- Dependencies/integration: produces one monolithic `iosm.o` from many IPC-related translation units.
- Risks: object-list drift would silently change feature coverage; debugfs objects only appear when `CONFIG_WWAN_DEBUGFS` is on.
- Study notes: the visible subset touches channel config, coredump, debugfs, and devlink pieces of this larger driver.
