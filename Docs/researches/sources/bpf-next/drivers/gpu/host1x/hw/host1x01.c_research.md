# Research: sources/bpf-next/drivers/gpu/host1x/hw/host1x01.c

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/host1x01.c`
Selects hardware generation 1 by defining `HOST1X_HW 1`, including the templated backend `.c` files, and wiring the resulting op tables in `host1x01_init()`. Integration role: compile-time specialization for Tegra20/Tegra30. Study note: almost all behavior comes from included template files, not this wrapper.
