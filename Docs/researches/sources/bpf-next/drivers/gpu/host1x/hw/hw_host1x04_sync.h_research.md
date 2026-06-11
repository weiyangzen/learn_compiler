# Research: sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x04_sync.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x04_sync.h`
Tegra124 sync register definitions with significantly moved offsets versus older SoCs. Integration role: required for generic backends to keep working despite a new register map. Study note: wait-base support still exists here, unlike newer generations.
