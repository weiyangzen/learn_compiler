# Research: sources/bpf-next/drivers/staging/media/av7110/Makefile

Source group: `group-003332-3c7be102bf8b`
Grouped report: `Docs/researches/groups/group-003332-3c7be102bf8b_research.md`

## `sources/bpf-next/drivers/staging/media/av7110/Makefile`
Purpose: build recipe for the AV7110 driver objects. It assembles `dvb-ttpci-objs`, conditionally adds `av7110_ir.o`, exposes `dvb-ttpci.o` under `CONFIG_DVB_AV7110`, and separately builds `sp8870.o`.

Integration role: the object list reflects subsystem partitioning: core, v4l, AV, CA, hardware interface, ipack, and filter logic. Study note: `ccflags-y` pulls in headers from several media subtrees, so this driver is tightly tied to legacy in-tree frontend/tuner infrastructure.
