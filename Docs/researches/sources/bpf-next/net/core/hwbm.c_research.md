# Research: sources/bpf-next/net/core/hwbm.c

Source group: `group-004048-0d449f8275ac`
Grouped report: `Docs/researches/groups/group-004048-0d449f8275ac_research.md`

## `sources/bpf-next/net/core/hwbm.c`
Purpose: helper routines for hardware buffer manager pools. Important symbols: `hwbm_buf_free()` frees pool buffers via `skb_free_frag()` or `kfree()` depending on `frag_size`; `hwbm_pool_refill()` allocates one buffer and optionally runs a pool-specific `construct()` callback; `hwbm_pool_add()` bulk-refills under `buf_lock`, enforces `size`/overflow constraints, updates `buf_num`, and logs warnings/debug output. Dependencies/config: depends on `struct hwbm_pool` policy fields (`frag_size`, `construct`, `size`, `buf_num`, mutex) and netdev fragment allocation. Integration role: utility layer for drivers that outsource RX buffer provisioning to hardware buffer managers. Risks/study notes: `construct()` failure is treated like allocation failure and drops the buffer; pool accounting is serialized by mutex but uses warning-and-return patterns rather than hard failures when limits are exceeded.
