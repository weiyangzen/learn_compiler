# Research: sources/bpf-next/drivers/soc/fsl/qbman/qman.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/qman.c`
- Core QMan software-portal driver: defines portal register layout, ring/management-command data structures, low-level EQCR/DQRR/MR/MC accessors, portal IRQ handling, frame-queue lifecycle APIs, congestion-group APIs, and ID allocator wrappers.
- Important symbols are the ring modes (`qm_eqcr_*`, `qm_dqrr_*`, `qm_mr_*`), packed HW command/result structs, `struct qm_portal`/`struct qman_portal`, portal polling paths (`__poll_portal_fast`, `__poll_portal_slow`), portal creation/destruction, FQ APIs (`qman_create_fq`, `qman_init_fq`, `qman_schedule_fq`, `qman_retire_fq`, `qman_oos_fq`, `qman_shutdown_fq`), and CGR helpers. ARM/ARM64 and non-ARM use different portal register offsets, so binary layout assumptions are arch-sensitive.
- Dependencies are `qman_priv.h`, DPAA cache/barrier helpers (`dpaa_*`), Linux IRQ/workqueue/waitqueue/per-CPU/gen_pool APIs, DMA mapping, and many `soc/fsl/qman.h` types/macros. Integration is via exported symbols used by higher-level DPAA drivers and by portal probe/setup code in `qman_ccsr.c` and `qman_portal.c`.
- Risks/study notes: heavy reliance on CPU affinity, local IRQ disabling, valid-bit ring protocol, and cache-coherent vs stashing behavior; many correctness checks are only under `CONFIG_FSL_DPAA_CHECKING`. Timeouts are busy-wait based. `qman_enqueue()` visibly returns `0` even if no EQCR entry was acquired, so callers cannot distinguish enqueue backpressure from success from this function alone.
