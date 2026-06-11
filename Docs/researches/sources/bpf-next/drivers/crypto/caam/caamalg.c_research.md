# Research: sources/bpf-next/drivers/crypto/caam/caamalg.c

Source group: `group-001224-9d881be293c8`
Grouped report: `Docs/researches/groups/group-001224-9d881be293c8_research.md`

## `sources/bpf-next/drivers/crypto/caam/caamalg.c`
- Purpose: main CAAM Crypto API backend for skcipher and AEAD. It owns per-transform context setup, shared-descriptor generation, request DMA mapping, job descriptor emission, completion handling, fallback paths, and algorithm registration.
- Important symbols/dependencies: core state lives in `struct caam_ctx`; request-side state in `aead_edesc` and `skcipher_edesc`; descriptor builders are split across `*_set_sh_desc()`, `init_*_job()`, and `*_edesc_alloc()`; request submission uses `caam_jr_enqueue()` directly or `crypto_engine` backlog handling; registration tables `driver_algs[]` and `driver_aeads[]` enumerate exposed algorithms and quirks (`rfc3686`, `geniv`, `nodkp`).
- Integration role: `caam_init_common()` allocates/maps JR-backed DMA state per transform, `caam_algapi_init()` filters algorithm tables against hardware capability registers, and successful registrations appear in `/proc/crypto`; shared descriptors are reused across requests while per-request job descriptors carry packet-specific SG/IV metadata.
- Risks/study notes: visible code paths are highly DMA- and descriptor-size-sensitive, with many inline-vs-DMA key decisions based on hardware descriptor-buffer limits; several `setauthsize()` helpers ignore the return value of shared-descriptor rebuild functions, which can hide descriptor construction failures; XTS falls back to software for unsupported key splits/older eras, and protected-key/blob paths introduce extra DMA bookkeeping that deserves close follow-up in the unseen teardown/decrypt paths.
