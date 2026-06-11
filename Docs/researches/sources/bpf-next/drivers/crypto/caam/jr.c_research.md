# Research: sources/bpf-next/drivers/crypto/caam/jr.c

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/jr.c`
- Purpose: job-ring transport backend. It probes JR devices, allocates/coherently maps input/output rings, handles interrupts and completion dequeue, load-balances JR allocation to consumers, and registers higher-level CAAM algorithms once at least one JR is active.
- Important symbols: global `driver_data` JR list, `register_algs()`/`unregister_algs()` with `active_devs`, `caam_jr_enqueue()` for submitting descriptors, `caam_jr_dequeue()` tasklet for completion matching, `caam_jr_alloc/free()` for consumer access, and PM-aware `caam_jr_suspend/resume()`.
- Dependencies: OF/platform/IRQ APIs, DMA mapping, ring register helpers from `regs.h`, descriptor headers for length extraction, internal state from `intern.h`, and crypto-engine.
- Integration role: central execution engine for all non-QI CAAM operations in this subset. RNG, PRNG, key generation, and likely other crypto APIs submit descriptors through this layer.
- Risks: completion matching searches software ring entries by DMA descriptor address and assumes uniqueness until unmapped; ordering and memory barriers are critical. Interrupt handler BUGs on JR error instead of recovering. Removal bails out if `tfm_count` is nonzero, warning that users may crash. PM logic has special cases for CAAM reset and OP-TEE reuse.
- Study notes: `caam_jr_enqueue()` and `caam_jr_dequeue()` are the hot path. Pay attention to `wmb()` before `inpring_jobadd`; the comment documents a real hardware ordering issue.
