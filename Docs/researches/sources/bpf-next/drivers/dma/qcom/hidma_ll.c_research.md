# Research: sources/bpf-next/drivers/dma/qcom/hidma_ll.c

Source group: `group-001269-05daa71c52b1`
Grouped report: `Docs/researches/groups/group-001269-05daa71c52b1_research.md`

## `sources/bpf-next/drivers/dma/qcom/hidma_ll.c`
- Purpose: HIDMA low-level hardware engine handling ring allocation, channel enable/disable/reset, TRE submission, EVRE consumption, and IRQ servicing.
- Important symbols/configuration: TRCA/EVCA register offsets, EVRE decoding bits, channel command/state enums, `ENABLE_IRQS`, `HIDMA_INCREMENT_ITERATOR`, error mask `HIDMA_ERR_INT_MASK`.
- Dependencies: coherent DMA allocation, polling helpers (`readl_poll_timeout`), KFIFO handoff queue, tasklets, and the shared structs/functions declared in `hidma.h`.
- Integration role: this is the hardware contract beneath `hidma.c`; it allocates aligned TRE/EVRE rings, translates high-level memcpy/memset requests into ring entries, tracks pending TREs by ring index, and reports completion/error back through callbacks and DMA status.
- Risks: completion bookkeeping depends on strict ordering between `pending_tre_list`, `tre_processed_off`, and EVRE arrival; error IRQs disable the engine globally and force-complete all pending TREs as failures; `hidma_ll_request()` immediately invokes the callback if non-NULL, which is unusual and worth tracing when following lifecycle.
- Study notes: interrupt commentary explicitly documents why relaxed MMIO access is considered safe on this hardware; `hidma_ll_setup()` is both initial bring-up and error-recovery path.
