# Research: sources/bpf-next/drivers/crypto/caam/jr.h

Source group: `group-001227-ffda4e015406`
Grouped report: `Docs/researches/groups/group-001227-ffda4e015406_research.md`

## `sources/bpf-next/drivers/crypto/caam/jr.h`
- Purpose: small public API for JR allocation and enqueue.
- Important symbols: `caam_jr_alloc()`, `caam_jr_free()`, and `caam_jr_enqueue()` callback contract.
- Dependencies: kernel `struct device`, `u32`.
- Integration role: consumer-facing entry point used by RNG/PRNG/keygen and likely other CAAM algorithm modules.
- Risks: none in the header itself; callers must obey the DMAable descriptor requirements documented in `jr.c`.
- Study notes: this is the narrow abstraction boundary for JR-backed consumers.
