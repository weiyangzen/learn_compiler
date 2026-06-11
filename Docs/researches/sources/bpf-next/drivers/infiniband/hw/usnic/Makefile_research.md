# Research: sources/bpf-next/drivers/infiniband/hw/usnic/Makefile

Source group: `group-002006-7fc7acca3f78`
Grouped report: `Docs/researches/groups/group-002006-7fc7acca3f78_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/Makefile`
Purpose: build recipe for the usNIC RDMA module. Important symbols/configuration: adds ENIC include path via `ccflags-y`, builds a single `usnic_verbs.o` from forwarding, transport, UIOM, vNIC, verbs, sysfs, and debugfs objects. Dependencies/integration: compile-time dependency on Cisco ENIC headers under `drivers/net/ethernet/cisco/enic`. Risks/study notes: object list reveals the real module decomposition and that verbs functionality is layered on top of forwarding, transport, and memory-mapping subsystems.
