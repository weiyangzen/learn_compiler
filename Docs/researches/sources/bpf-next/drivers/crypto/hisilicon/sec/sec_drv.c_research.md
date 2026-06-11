# Research: sources/bpf-next/drivers/crypto/hisilicon/sec/sec_drv.c

Source group: `group-001235-950dd80d8d7a`
Grouped report: `Docs/researches/groups/group-001235-950dd80d8d7a_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/sec/sec_drv.c`
- Purpose: platform driver and hardware queue manager for the legacy SEC accelerator found on Hip06/Hip07.
- Important symbols/configuration: extensive MMIO register definitions for SEC common/SAA/queue blocks; `sec_hw_init()` programs clocks, reset, cache/QoS/hash settings, SAA enablement, and per-queue stream IDs; `sec_queue_*` helpers own ring memory, queue registers, and IRQs.
- Main flow: `sec_probe()` sets DMA mask, allocates `sec_dev_info`, creates a DMA pool for hardware SGLs, initializes base hardware, configures 16 queues, installs threaded IRQs, registers crypto algorithms, and publishes the device in a global array for queue allocation. `sec_remove()` reverses that.
- Dependencies/integration: platform bus with OF/ACPI match tables, `sec_algs_register()` / `sec_algs_unregister()`, IOMMU presence affecting hardware mode, and queue consumers calling `sec_queue_alloc_start_safe()` from algorithm contexts.
- Queue/completion role: `sec_queue_send()` writes BDs into the command ring; IRQ thread `sec_isr_handle()` consumes out-of-order completions, tracks reordered completions with `unprocessed`, and dispatches algorithm callbacks in original sequence.
- Risks: global device selection/load balancing is extremely simple and ignores NUMA/CPU locality; queue start/stop/IRQ sequencing is manual; completion ordering relies on bitmap bookkeeping and shared `expected`; multiple register helpers silently ignore invalid inputs; typo-like macros (`FROCE`) are cosmetic but signal older code quality.
- Study notes: read this as two layers: device-wide bootstrap (`sec_base_init`, `sec_hw_init`) and per-queue transport (`sec_queue_*`, IRQ path). The key ABI pieces are the ring layouts and queue pointer registers.
