# Research: sources/bpf-next/drivers/block/rnbd/Makefile

Source group: `group-001067-01978c2285fa`
Grouped report: `Docs/researches/groups/group-001067-01978c2285fa_research.md`

## `sources/bpf-next/drivers/block/rnbd/Makefile`
- Purpose: build rules for RNBD client/server objects.
- Important symbols/configuration: adds include path `-I$(srctree)/drivers/infiniband/ulp/rtrs`; client composite object is `rnbd-client-y := rnbd-clt.o rnbd-clt-sysfs.o`; server composite object is `rnbd-server-y := rnbd-srv.o rnbd-srv-sysfs.o rnbd-srv-trace.o`.
- Dependencies: `CFLAGS_rnbd-srv-trace.o = -I$(src)` suggests locally generated or local-header trace definitions for the server trace unit.
- Integration role: ties `CONFIG_BLK_DEV_RNBD_CLIENT` and `CONFIG_BLK_DEV_RNBD_SERVER` to separately linked module objects, matching the Kconfig split.
- Risks: include-path coupling to the RTRS tree means RNBD sources expect RTRS internal headers/layout, not just exported interfaces. The server trace object has a special include requirement that may matter for trace header generation.
- Study notes: this Makefile confirms there are separate sysfs frontends for client and server and only the server currently has an explicit trace compilation unit.
