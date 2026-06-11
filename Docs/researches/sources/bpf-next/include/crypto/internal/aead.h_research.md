# Research: sources/bpf-next/include/crypto/internal/aead.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/aead.h`
Internal AEAD template/instance header exposing `aead_instance`, `crypto_aead_spawn`, request/context accessors, queue helpers, and register/unregister entry points. It layers on public AEAD plus `algapi`; integration role is enabling templates/wrappers to grab child AEADs and size request/DMA context correctly. Study `aead_request_ctx_dma()`, `crypto_aead_set_reqsize*_dma()`, and instance/spawn conversions because alignment and instance layout are ABI-sensitive.
