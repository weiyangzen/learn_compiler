# Research: sources/bpf-next/include/linux/dma/ti-cppi5.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/dma/ti-cppi5.h`
Defines Texas Instruments CPPI5 DMA descriptor ABI: packed host, monolithic, and transfer-request (TR) layouts plus the bitfield constants and inline accessors used to build, inspect, size, and reset descriptors. Key symbols are `struct cppi5_desc_hdr_t`, `struct cppi5_host_desc_t`, TR record structs (`cppi5_tr_type0_t`..`type15_t`), response/status enums, and helpers like `cppi5_hdesc_calc_size()`, `cppi5_trdesc_init()`, and `cppi5_tr_set_trigger()`. Dependencies are kernel bit helpers, printk/hex dump, `dma_addr_t`, and alignment macros; integration role is a shared hardware-facing contract for TI UDMA/packet DMA drivers. Risks/study notes: many fields are raw bit encodings with minimal validation, `__packed`/alignment requirements are ABI-critical, pointer arithmetic on `void *` in PSDATA/SWDATA helpers relies on kernel compiler behavior, and callers must honor maximum PS data sizes, record sizes, and return-ring conventions.
