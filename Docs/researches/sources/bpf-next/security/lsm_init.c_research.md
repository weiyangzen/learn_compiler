# Research: sources/bpf-next/security/lsm_init.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/lsm_init.c`
Purpose: main LSM framework initialization and ordering engine. Important symbols: command-line parsers (`lsm_choose_security()`, `lsm_choose_lsm()`, `lsm_debug_enable()`), enable-state helpers, ordering/parsing (`lsm_order_append()`, `lsm_order_parse()`), blob sizing (`lsm_blob_size_update()`, `lsm_prepare()`), initialization (`lsm_init_single()`, `security_add_hooks()`, `early_security_init()`, `security_init()`), and staged initcall runners. Dependencies: linker-defined LSM sections, `lsm.h`, static calls, slab cache creation, early current cred/task blob allocation. Integration role: determines which LSMs run, in what order, and how blob offsets are assigned; Landlock/LoadPin/Lockdown all plug into this path. Risks/study notes: ordering and exclusivity are policy-critical; blob offset assignment mutates per-LSM `blobs` structures in place, so reading those values only makes sense after `lsm_prepare()`.
