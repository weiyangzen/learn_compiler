# Research: sources/bpf-next/drivers/staging/media/ipu7/ipu7-bus.c

Source group: `group-003337-3e1148639615`
Grouped report: `Docs/researches/groups/group-003337-3e1148639615_research.md`

## `sources/bpf-next/drivers/staging/media/ipu7/ipu7-bus.c`
- Purpose: auxiliary-bus wrapper for IPU7 subdevices plus a custom runtime-PM domain.
- Important symbols: `ipu7_bus_initialize_device()`, `ipu7_bus_add_device()`, `ipu7_bus_del_devices()`, PM callbacks `bus_pm_runtime_suspend/resume()`.
- Dependencies: auxiliary bus, PM runtime/domain APIs, `ipu7-boot.h`, `ipu7-dma.h`, `ipu7.h`.
- Integration role: turns ISYS/PSYS into auxiliary devices hanging off the PCI parent and routes their runtime PM through buttress power-up/down helpers.
- Risks: suspend/resume error handling is asymmetric and returns `-EBUSY`/`-EIO` in recovery paths; `ipu7_bus_release()` frees both `pdata` and the bus device, so ownership of `pdata` is transferred here.
- Study notes: this file explains why many later helpers take `struct ipu7_bus_device *adev` instead of touching PCI directly.
