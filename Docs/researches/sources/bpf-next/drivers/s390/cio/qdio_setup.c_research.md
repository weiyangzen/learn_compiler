# Research: sources/bpf-next/drivers/s390/cio/qdio_setup.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/qdio_setup.c`
- Purpose: allocates QDIO queues/buffers, builds QIB/QDR/SLIB/SL/SLSB structures, and queries SSQD capabilities.
- Important symbols: `qdio_alloc_buffers/free/reset_buffers`, `qdio_allocate_qs/free_queues`, `qdio_setup_get_ssqd`, `qdio_setup_ssqd_info`, `qdio_setup_irq`, `qdio_shutdown_irq`.
- Dependencies: `qdio.h` data structures, CHSC SSQD helpers, CCW device handler replacement, and CSS general characteristics.
- Integration role: construction/configuration layer invoked by `qdio_allocate()` and `qdio_establish()`.
- Risks: queue descriptors and storage lists are raw DMA-addressed structures; alignment and zeroing requirements are strict. `setup_queues_misc()` zeroes the queue object after capturing `sl_page/sl/slib`, so that preservation pattern must stay intact.
- Study notes: `check_and_setup_qebsm()` is the feature gate that decides whether runtime uses the subchannel token path.
