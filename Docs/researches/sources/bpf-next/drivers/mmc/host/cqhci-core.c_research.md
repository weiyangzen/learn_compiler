# Research: sources/bpf-next/drivers/mmc/host/cqhci-core.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/cqhci-core.c`
- Purpose: core CQHCI (eMMC command queue engine) implementation for MMC hosts, handling descriptor allocation, request submission, IRQ completion, timeout/error recovery, and platform/MMC core registration.
- Important symbols/config: `DCMD_SLOT=31`, `NUM_SLOTS=32`, `struct cqhci_slot`, `cqhci_host_alloc_tdl()`, `__cqhci_enable()/__cqhci_disable()`, `cqhci_request()`, `cqhci_irq()`, `cqhci_recovery_start()/finish()`, `cqhci_cqe_ops`, `cqhci_init()`, `cqhci_pltfm_init()`. Descriptor sizing depends on `CQHCI_TASK_DESC_SZ_128`, `dma64`, and `CQHCI_QUIRK_SHORT_TXFR_DESC_SZ`.
- Dependencies: Linux MMC core (`mmc_host`, `mmc_request`, `mmc_cqe_request_done()`), DMA API, scatterlists, waitqueues/spinlocks, MMIO via `cqhci_readl/writel()`, optional host callbacks in `cq_host->ops`, and crypto helper `cqhci_crypto_*`.
- Integration role: sits between generic MMC CQE callbacks and controller-specific wrappers. Host drivers populate `struct cqhci_host`, possibly override descriptor/register behavior, then expose this engine via `mmc->cqe_ops`.
- Risks: recovery is stateful and lock-sensitive; `qcnt`, `slot[tag].mrq`, `recovery_halt`, and IRQ completion ordering must remain consistent. Descriptor memory is manually sized and split across task/link/transfer regions, so off-by-one or queue-depth mismatches would be serious. Direct-command detection uses `mrq->cmd ? DCMD_SLOT : mrq->tag`, which is unusual and worth checking against caller conventions.
- Study notes: follow the lifecycle `cqhci_init()` -> `cqhci_enable()` -> `cqhci_request()` -> `cqhci_irq()` -> recovery paths. The error model is “mark request(s), halt CQE, clear tasks, complete all outstanding MRQs with synthesized errors”.
