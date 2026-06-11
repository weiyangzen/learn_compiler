# Research: sources/bpf-next/drivers/crypto/hisilicon/sec/sec_drv.h

Source group: `group-001235-950dd80d8d7a`
Grouped report: `Docs/researches/groups/group-001235-950dd80d8d7a_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/sec/sec_drv.h`
- Purpose: shared public header for the legacy SEC driver and algorithm layer, defining BD layout, queue structures, SGL format, and exported queue/algo interfaces.
- Important symbols: `struct sec_bd_info` is the device BD wire format with all bitfield masks/shifts; `struct sec_queue`, `sec_queue_ring_*`, `sec_hw_sge`, `sec_hw_sgl`, `sec_request`, and `sec_request_el` define the runtime transport and async request bookkeeping; `enum sec_cipher_alg` maps software algorithm identities to hardware encodings.
- Dependencies/integration: consumed by both `sec_drv.c` and `sec_algs.c`; exposes queue APIs `sec_queue_send`, `sec_queue_can_enqueue`, `sec_queue_alloc_start_safe`, `sec_queue_stop_release`, and algorithm registration functions.
- Risks: hardware descriptor header is ABI-critical; duplicate `#define SEC_MAX_SGE_NUM` appears twice; comments mention some unused fields and future expansion, so structure changes must be very conservative.
- Study notes: this file is the best single reference for legacy SEC binary interface details and the contract between queue transport and crypto frontend.
