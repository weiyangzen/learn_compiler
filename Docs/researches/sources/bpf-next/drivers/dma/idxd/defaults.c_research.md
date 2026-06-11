# Research: sources/bpf-next/drivers/dma/idxd/defaults.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idxd/defaults.c`
Loads default configuration for configurable IAA devices. It hardwires WQ0 and engine0 into group0, creates a dedicated kernel work queue named `iaa_crypto`, sets size/priority/type, and increments group counters. Integration role is a platform default loaded from `init.c` through `idxd_driver_data.load_device_defaults`. Risk is mostly policy: this assumes a one-WQ, one-engine default topology and fails if WQ0 is already not disabled.
