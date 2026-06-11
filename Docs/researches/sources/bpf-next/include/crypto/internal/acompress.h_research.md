# Research: sources/bpf-next/include/crypto/internal/acompress.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/acompress.h`
Internal async compression API for algorithm authors: `acomp_alg`, per-CPU stream support, `acomp_walk`, registration helpers, and fallback/on-stack request helpers (`ACOMP_FBREQ_ON_STACK`). It builds on `crypto/acompress.h`, `algapi`, scatterwalk, workqueues, and per-CPU state. Risks center on request flag interpretation (virt vs SG, DMA vs non-DMA), stream locking, and correct fallback cloning of request metadata.
