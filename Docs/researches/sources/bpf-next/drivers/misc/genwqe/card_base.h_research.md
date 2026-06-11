# Research: sources/bpf-next/drivers/misc/genwqe/card_base.h

Source group: `group-002303-2c595d534865`
Grouped report: `Docs/researches/groups/group-002303-2c595d534865_research.md`

## `sources/bpf-next/drivers/misc/genwqe/card_base.h`
- Purpose: central internal header for the GenWQE module, defining the driver’s shared state, queue structures, DMA mapping abstractions, debug/FFDC enums, and cross-file function contracts.
- Important symbols: `struct genwqe_dev`, `struct ddcb_queue`, `struct ddcb_requ`, `struct dma_mapping`, `struct genwqe_sgl`, constants such as `GENWQE_MAX_VFS`, `GENWQE_DDCB_MAX`, `GENWQE_HEALTH_CHECK_INTERVAL`, and error-injection bits `GENWQE_INJECT_*`.
- Dependencies/config: includes kernel PCI/cdev/debugfs APIs plus public ABI pieces from `<linux/genwqe/genwqe_card.h>` and private register/layout definitions from `"genwqe_driver.h"`.
- Integration role: every GenWQE compilation unit depends on this header for shared layout and helper declarations, especially queue execution, MMIO accessors, FFDC capture, user memory mapping, and service-layer/device-creation interfaces.
- Risks: many operational limits are fixed compile-time macros, so behavior such as queue depth, timeouts, and VF counts is baked into the module; internal comments describe fragile recovery/file-descriptor interactions, which explains why several structures track process ownership and async notification explicitly.
- Study notes: this file is the best map of subsystem boundaries: PCI lifecycle in `card_base`, queue execution in DDCB helpers, user mappings via `dma_mapping`/`genwqe_sgl`, and MMIO/register access via `__genwqe_{read,write}{l,q}`.
