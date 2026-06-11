# Research: sources/bpf-next/drivers/soc/fsl/dpio/dpio-service.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/dpio/dpio-service.c`
- Purpose: high-level runtime service API around a QBMan software portal, exported to other drivers via `soc/fsl/dpaa2-io.h`.
- Important symbols: `struct dpaa2_io` holds portal descriptors, locks, notification list, DIM state, and counters; `service_select*()` implement CPU-affine or round-robin portal selection; exported APIs cover notification registration/rearm, pull dequeue, enqueue, buffer acquire/release, store management, queue/buffer-pool queries, and IRQ coalescing/DIM updates.
- Dependencies/integration: thin wrapper over `qbman_swp_*` operations from `qbman-portal.*`; uses `device_link_add()` when binding notification producers to a DPIO service; DIM integration comes from `linux/dim.h`.
- Risks: `service_select()` assumes `dpio_list` is non-empty and directly dereferences `dpio_list.next`; `dpaa2_io_service_deregister()` ignores its `service` argument and uses `ctx->dpio_private`; portal list/array lifetime is manual, and `dpaa2_io_down()` frees the object without an explicit `qbman_swp_finish()` in visible code.
- Study notes: adaptive coalescing is software-only state toggling on `d->swp->use_adaptive_rx_coalesce`; actual timer programming happens through `dpaa2_io_set_irq_coalescing()`.
