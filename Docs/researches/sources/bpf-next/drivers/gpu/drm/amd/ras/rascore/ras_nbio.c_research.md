# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_nbio.c

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_nbio.c`
Purpose: NBIO abstraction for selecting interrupt/memory-partition helpers by NBIO IP version and enabling/disabling related IRQs. Important symbols: `ras_nbio_hw_init/fini`, `ras_nbio_handle_irq_error`, `ras_nbio_get_ip_funcs`; depends on `config->nbio_cfg.nbio_sys_fn` and versioned ops such as `ras_nbio_v7_9`; integration role is the bridge between platform IRQ control and RAS fatal-event handling; risk: the `data` argument is currently unused, so handler context is effectively register-driven only.
