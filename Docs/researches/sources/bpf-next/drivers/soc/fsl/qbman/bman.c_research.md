# Research: sources/bpf-next/drivers/soc/fsl/qbman/bman.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/bman.c`
- Purpose: DPAA1 Buffer Manager portal runtime: portal register model, release-command ring (RCR), management-command interface, IRQ handling for portal-local events, pool allocation, and buffer acquire/release APIs.
- Important symbols: low-level structs `bm_rcr`, `bm_mc`, `bm_portal`; `bman_create_affine_portal()` and `portal_isr()` manage per-CPU portals; exported APIs `bman_new_pool()`, `bman_free_pool()`, `bman_release()`, `bman_acquire()`, `bman_get_bpid()`.
- Dependencies/integration: uses shared helpers from `bman_priv.h`/`dpaa_sys.h`, pool ID allocator `bm_bpalloc` from `bman_ccsr.c`, and per-CPU affine portals created by `bman_portal.c`.
- Risks: heavy dependence on cache-coherent vs cache-inhibited access patterns and valid-bit ring protocols; `get_affine_portal()` requires affine per-CPU portals to exist; timeouts in release/acquire paths are fixed microsecond loops.
- Study notes: API tests later rely on `bman_ip_rev` because revision 2.0/2.1 mask buffer addresses to 40 bits.
