# Research: sources/bpf-next/drivers/dma/idxd/bus.c

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idxd/bus.c`
Defines the custom `dsa` bus that IDXD devices, work queues, cdevs, and user-context pseudo-devices live on. The file implements driver registration helpers, type-based match logic (`idxd_config_bus_match()`), simple probe/remove dispatch to `struct idxd_device_driver`, and a bus uevent with `MODALIAS=idxd:t%d`. Integration role is foundational: later files bind `idxd`, `dmaengine`, and `user` logical drivers through this bus, not directly through PCI. Study risk is low, but the model depends on correct `idxd_dev.type` assignment everywhere else.
