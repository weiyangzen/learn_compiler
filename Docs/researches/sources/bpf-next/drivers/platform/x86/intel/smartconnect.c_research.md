# Research: sources/bpf-next/drivers/platform/x86/intel/smartconnect.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/smartconnect.c`
Minimal ACPI driver that probes `INT33A0`, checks `GAOS`, and calls `SAOS(0)` to disable Intel Smart Connect if enabled. It has no exported API and exists as one-shot firmware policy enforcement; main study note is that failure of `SAOS` is ignored after logging intent, so probe always succeeds unless the initial `GAOS` read fails.
