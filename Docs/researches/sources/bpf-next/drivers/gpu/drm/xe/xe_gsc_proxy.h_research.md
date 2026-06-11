# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_gsc_proxy.h

Source group: `group-001834-0e0f060c8bb2`
Grouped report: `Docs/researches/groups/group-001834-0e0f060c8bb2_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_gsc_proxy.h`
Purpose: public proxy API for init/start/request handling and IRQ dispatch. Important symbols: `xe_gsc_proxy_init()`, `xe_gsc_proxy_start()`, `xe_gsc_proxy_init_done()`, `xe_gsc_wait_for_proxy_init_done()`, `xe_gsc_proxy_request_handler()`, `xe_gsc_proxy_irq_handler()`. Dependencies/integration: called from GSC worker and GT interrupt flow. Risks/study: header exposes state transitions but not locking requirements; those live in `xe_gsc_proxy.c`.
