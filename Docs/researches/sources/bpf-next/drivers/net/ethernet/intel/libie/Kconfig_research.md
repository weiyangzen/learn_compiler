# Research: sources/bpf-next/drivers/net/ethernet/intel/libie/Kconfig

Source group: `group-002525-5ead00072d10`
Grouped report: `Docs/researches/groups/group-002525-5ead00072d10_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/libie/Kconfig`
Purpose: Kconfig for Intel-specific library layers on top of `libeth`.

Important symbols/configuration: `CONFIG_LIBIE` selects `LIBETH`; `CONFIG_LIBIE_ADMINQ` enables admin-queue helpers; `CONFIG_LIBIE_FWLOG` selects `LIBIE_ADMINQ` and enables firmware logging support.

Dependencies: Kconfig and `LIBETH`.

Integration role: defines three layers: generic Intel Ethernet helpers, adminq ABI helpers, and firmware logging support.

Risks: none in code terms; feature availability depends on configuration granularity.

Study notes: the layering mirrors the `Makefile`: `libie` base, then adminq, then fwlog.
