# Research: sources/bpf-next/drivers/crypto/caam/qi.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/qi.h`
- Purpose: public API and data structures for CAAM/QI consumers.
- Important symbols/configuration: `CAAM_QI_MEMCACHE_SIZE`, global `caam_congested`, opaque-ish `struct caam_drv_ctx`, request struct `struct caam_drv_req`, callback type `caam_qi_cbk`, operation enum, and lifecycle calls `caam_drv_ctx_init`, `caam_qi_enqueue`, `caam_drv_ctx_update`, `caam_drv_ctx_rel`, plus cache helpers.
- Dependencies: QMan types, crypto alignment macros, descriptor limits via `MAX_SDLEN`, and common CAAM headers.
- Integration role: the caller-facing contract for algorithm modules that want to use the QI transport instead of direct JRs.
- Risks: comments describe `caam_drv_ctx_busy()` but the visible header only declares it without an implementation in this subset, so users must verify where it is defined. `struct caam_drv_req` contents must remain DMA-stable until callback completion.
- Study notes: the header comments are useful for understanding transport expectations even without the higher-level algorithm users shown here.
