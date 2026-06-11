# Research: sources/bpf-next/drivers/soc/fsl/dpio/qbman-portal.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/dpio/qbman-portal.c`
- Purpose: core QBMan software-portal implementation for DPAA2 DPIO, including enqueue/dequeue/release/acquire rings, management commands, push/pull configuration, notification control, FQ/BP queries, and IRQ coalescing.
- Important symbols: `struct qbman_swp` state is initialized by `qbman_swp_init()`; function-pointer dispatch (`qbman_swp_enqueue_ptr`, `*_pull_ptr`, `*_dqrr_next_ptr`, `*_release_ptr`) switches between direct and memory-backed portal modes based on QMan revision; `qbman_swp_mc_*()` provides the management-command protocol; `qbman_swp_dqrr_next_*()` and `qbman_result_has_new_result()` implement DQ result handling.
- Dependencies/integration: heavily coupled to `qbman-portal.h` structures/macros and to hardware register layout; used by `dpio-service.c`.
- Risks: global function pointers are mutated in `qbman_swp_init()`, so mixed portal revisions in one kernel would share the last-selected implementation; ring accounting and memory barriers are delicate; reset-bug workaround paths are easy to regress.
- Study notes: QMan revision `>= 5000` flips to memory-backed mode, larger EQCR ring size, and runtime-triggered command submission.
