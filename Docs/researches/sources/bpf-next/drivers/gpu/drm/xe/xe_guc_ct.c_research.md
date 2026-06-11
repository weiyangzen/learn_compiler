# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ct.c

Source group: `group-001836-9112b0721518`
Grouped report: `Docs/researches/groups/group-001836-9112b0721518_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_ct.c`
- Implements the GuC CT transport: CTB allocation/registration, H2G send path, blocking request/response fencing, G2H parsing/dispatch, IRQ fast path, runtime PM interactions, safe-mode polling fallback, and debug “dead CT” capture.
- Important mechanisms are CTB layout constants, `xe_guc_ct_init*()`, `xe_guc_ct_enable()/restart()/disable()/stop()`, `guc_ct_send_recv()`, `parse_g2h_*()`, `process_g2h_msg()`, and the credit accounting over `h2g.info.space`, `g2h.info.space`, and `g2h_outstanding`.
- Integration role is the core transport under most GuC services. Risks are concurrency and recovery complexity: mixed mutex/spinlock domains, credit deadlock handling, retry/cancel races for fenced requests, runtime-suspend exceptions, and many debug-only corruption checks that imply this path is failure-sensitive.
