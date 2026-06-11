# Research: sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-core.c

Source group: `group-002181-d1225ccabe87`
Grouped report: `Docs/researches/groups/group-002181-d1225ccabe87_research.md`

## `sources/bpf-next/drivers/media/platform/arm/mali-c55/mali-c55-core.c`
Core platform driver: probe/remove, power management, IRQ handling, context-buffer management, media graph registration, async sensor discovery, and hardware capability checks. Important symbols are the IO helpers (`mali_c55_*write/read/update_bits`, `mali_c55_ctx_*`), `mali_c55_media_frameworks_init()`, `mali_c55_pipeline_ready()`, `mali_c55_isr()`, and the runtime PM hooks. It integrates every other Mali-C55 module and owns the synchronization between frame start IRQs, config swapping, parameter writes, statistics capture, and output buffer scheduling. Risks/study notes: `mali_c55_remove()` does not visibly disable runtime PM or power off hardware, `of_reserved_mem_device_init()` has no paired release in this subset, ISR work is threaded and fairly heavy by design, and ping/pong support is required because single-space mode is intentionally unsupported.
