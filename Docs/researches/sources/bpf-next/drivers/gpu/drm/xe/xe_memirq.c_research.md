# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_memirq.c

Source group: `group-001839-aaf70551c3b7`
Grouped report: `Docs/researches/groups/group-001839-aaf70551c3b7_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_memirq.c`
- Purpose: implements memory-based interrupt reporting, where engines/GuC write interrupt source/status bytes into memory instead of relying solely on MMIO status registers.
- Key symbols: `xe_memirq_init()` allocates and initializes the report pages; `xe_memirq_source_ptr()/status_ptr()/enable_ptr()` hand GGTT addresses to LRC/GuC setup; `xe_memirq_init_guc()` programs GuC self-config KLVs; `xe_memirq_handler()` and `xe_memirq_hwe_handler()` dispatch byte-vector interrupts.
- Dependencies/configuration: active only when `xe_device_uses_memirq(xe)`; depends on UC system BO allocation, GuC self-config, engine IRQ offsets, and MSI-X rules that duplicate report pages per engine instance.
- Integration role: this is the IRQ backend for scalable VF / high-fanout engine interrupt delivery and is consumed both by LRC setup and top-level IRQ handling.
- Risks/study notes: visible `memirq->enabled` state is only written in reset/postinstall here and not checked during dispatch, so higher-level IRQ gating is assumed; the protocol expects bytes to become `0xff`, with any other nonzero value treated as suspicious but still consumed.
