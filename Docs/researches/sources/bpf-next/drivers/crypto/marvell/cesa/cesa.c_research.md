# Research: sources/bpf-next/drivers/crypto/marvell/cesa/cesa.c

Source group: `group-001244-29fa1612e573`
Grouped report: `Docs/researches/groups/group-001244-29fa1612e573_research.md`

## `sources/bpf-next/drivers/crypto/marvell/cesa/cesa.c`
- Purpose: core Marvell CESA engine driver. It owns device/engine probe, IRQ handling, queueing, engine rearming, SRAM/DMA resources, and algorithm registration.
- Important symbols: `mv_cesa_queue_req()` enqueues async crypto requests and optionally chains TDMA work; `mv_cesa_int()` is the threaded interrupt handler that processes the active request, rearms the engine, and completes pending requests; capability tables (`orion_caps`, `kirkwood_caps`, `armada_*_caps`) define supported algorithms and engine counts by SoC.
- Dependencies: `cesa.h`, platform/OF/MBUS APIs, DMA pools, clocks, threaded IRQs, scatterlists, and crypto algorithm registration.
- Integration role: singleton device layer (`cesa_dev`) below cipher/hash implementations; it creates per-engine queues and SRAM mappings, then registers the skcipher/ahash algorithms exported by companion files.
- Risks: only one CESA device is allowed globally; interrupt/completion logic mixes active request state, backlog handling, and a software complete queue, so ordering bugs would be subtle; probe cleanup must release per-engine SRAM resources correctly.
- Study notes: TDMA is optional by SoC; when unavailable, requests fall back to a standard SRAM-copy path.
