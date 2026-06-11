# Research: sources/bpf-next/drivers/net/can/ctucanfd/Makefile

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/ctucanfd/Makefile`
Kbuild aggregation for CTU CAN FD: the common object is `ctucanfd_base.o`, while PCI and platform frontends build as separate modules when enabled. This file defines the linkage boundary between bus wrappers and the shared implementation. Study note: all functional logic lives outside this file; it is useful mainly for mapping config symbols to object names.
