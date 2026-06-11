# Research: sources/bpf-next/drivers/pnp/manager.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/manager.c`
Purpose: generic PnP resource assignment, activation, and disable logic. Important symbols: `pnp_assign_{port,mem,irq,dma}()`, `pnp_assign_resources()` over independent/dependent option sets, `pnp_auto_config_dev()`, and the protocol-facing `pnp_start_dev()/pnp_stop_dev()/pnp_activate_dev()/pnp_disable_dev()`. Dependencies/integration: relies on protocol capability flags plus `pnp_check_*` conflict checks and resource-list helpers. Risks/study notes: IRQ/DMA selection heuristics are fixed-priority tables tuned for classic PC assumptions; auto-assignment only removes `IORESOURCE_AUTO` entries on failure, so caller-visible state can still reflect previous manual resources.
