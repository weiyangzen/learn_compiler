# Research: sources/bpf-next/include/crypto/internal/skcipher.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/skcipher.h`
Internal skcipher/lskcipher framework for template authors and walkers. It defines instance/spawn types, `skcipher_walk`, reqsize/DMA helpers, registration APIs, simple-mode helpers (`skcipher_ctx_simple`), and public-child grabbing for both classic and linear skcipher forms. Risks are numerous: walk semantics, block/chunk/state sizing, alignment, simple-template child ownership, and distinguishing `skcipher` from `lskcipher` continuations.
