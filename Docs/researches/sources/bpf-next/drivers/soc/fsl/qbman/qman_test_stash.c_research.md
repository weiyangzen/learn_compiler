# Research: sources/bpf-next/drivers/soc/fsl/qbman/qman_test_stash.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/qman_test_stash.c`
- Stress-style stash/cache test: builds a ring of per-CPU “hot potato” handlers, each with stashed RX FQ state and a TX FQ, and repeatedly forwards a DMA-mapped frame across CPUs while validating and transforming the frame payload with LFSR-derived XOR mixers.
- Important symbols are `HP_PER_CPU`, `HP_LOOPS`, `HP_NUM_WORDS`, `struct hp_handler`, `struct hp_cpu`, staged init (`create_per_cpu_handlers`, `init_phase2`, `init_phase3`), `special_handler`, and the dequeue callbacks `normal_dqrr`/`special_dqrr`. Stashing is configured through `QM_FQCTRL_CTXASTASHING` plus `qm_fqd_set_stashing()`.
- Depends on QMan FQ APIs, per-CPU and SMP call helpers, slab cache allocation, DMA mapping via `qman_dma_portal`, and waitqueues/kthreads. Integration role is deeper validation of portal stashing behavior and cross-CPU cache effects.
- Risks/study notes: tightly coupled to CPU availability and affinity; skips on single-CPU systems. Error handling is mostly `WARN_ON`-driven and may leak partial setup on early failure. The test assumes portal DMA mapping via the shared `qman_dma_portal` is available and correct.
