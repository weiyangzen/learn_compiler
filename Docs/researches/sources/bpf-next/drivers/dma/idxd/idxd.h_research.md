# Research: sources/bpf-next/drivers/dma/idxd/idxd.h

Source group: `group-001263-e20ab41cca77`
Grouped report: `Docs/researches/groups/group-001263-e20ab41cca77_research.md`

## `sources/bpf-next/drivers/dma/idxd/idxd.h`
Primary internal contract for the IDXD subsystem: device/work-queue/group/engine/user/cdev structs, enums, helpers, exported APIs, and many inline policy checks. Important areas are the layered object model (`idxd_device`, `idxd_wq`, `idxd_desc`, `idxd_irq_entry`), the `idxd_device_driver` abstraction for subdrivers on the `dsa` bus, PASID/work-queue mode helpers, portal offset/address helpers, and the exported control/submission/debug APIs used across the other `.c` files. Integration role is broad: virtually every IDXD source file depends on it plus `registers.h`. Study note: many behaviors are encoded in inline helpers rather than one state machine file, so reading this header is necessary to understand mode distinctions like dedicated/shared and kernel/user.
