# Research: sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x01_sync.h

Source group: `group-001847-a78e5601f599`
Grouped report: `Docs/researches/groups/group-001847-a78e5601f599_research.md`

## `sources/bpf-next/drivers/gpu/host1x/hw/hw_host1x01_sync.h`
Defines Tegra20/30 sync register offsets and field extraction helpers: syncpoints, threshold interrupts, wait bases, command FIFO peek, CBREAD/CBSTAT, MLOCK owners, and CPU increments. Integration role: hardware description for interrupt, debug, and syncpoint backends. Study note: many generic algorithms in `intr_hw.c` and `debug_hw_1x01.c` are thin wrappers around these macros.
