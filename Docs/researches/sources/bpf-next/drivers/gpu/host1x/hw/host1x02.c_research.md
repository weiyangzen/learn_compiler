# Research: sources/bpf-next/drivers/gpu/host1x/hw/host1x02.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x02.c`
Same wrapper pattern as 1x01, but for `HOST1X_HW 2` / Tegra114 and its op-table binding. Integration is compile-time specialization; study note: behavior differences come from included headers and `#if HOST1X_HW >= 2` code paths.
