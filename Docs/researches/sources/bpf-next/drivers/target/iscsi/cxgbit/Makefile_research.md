# Research: sources/bpf-next/drivers/target/iscsi/cxgbit/Makefile

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/target/iscsi/cxgbit/Makefile`
- Build manifest for the Chelsio iSCSI target offload driver.
- Important symbols/config: adds include paths into Chelsio `cxgb4`, `libcxgb`, and local iSCSI target headers; builds `cxgbit.o` from `cxgbit_main.o`, `cxgbit_cm.o`, `cxgbit_target.o`, and `cxgbit_ddp.o`.
- Dependencies/integration: compile-time coupled to both Chelsio Ethernet driver internals and the iSCSI target stack. Study notes: the extra include paths are a maintenance signal that this module consumes non-generic driver-private interfaces.
