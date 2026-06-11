# Research: sources/bpf-next/include/crypto/internal/hash.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/internal/hash.h`
Main internal hash framework header for ahash/shash/template authors. It defines feature flags, `ahash_instance`/`shash_instance`, spawn types, hash walking, request/state export-core helpers, fallback-on-stack support, and many ctx/reqsize accessors. Integration is broad across async/sync hash wrappers; risks include subtle flag semantics, DMA alignment, block-only coresize handling, and correct cloning/zeroization of fallback requests.
