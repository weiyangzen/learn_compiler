# Research: sources/bpf-next/drivers/crypto/nx/nx.h

Source group: `group-001247-97dc83ad0177`
Grouped report: `Docs/researches/groups/group-001247-97dc83ad0177_research.md`

## `sources/bpf-next/drivers/crypto/nx/nx.h`
Purpose: shared public header for the NX encryption side. Important symbols: `struct nx_sg`, OF property parsing structs (`msc_triplet`, `max_sync_cop`, `alg_props`, `nx_of`), stats/state containers (`nx_stats`, `nx_crypto_driver`, `nx_crypto_ctx`), AEAD/private request-context structs, and function prototypes for context init, SG building, and hcall execution. Dependencies/integration: ties together algorithm files, `nx.c`, and `nx_debugfs.c`; exposes the global `nx_driver` and all algorithm descriptors. Risks/study notes: `nx_crypto_ctx` packs hardware-facing CPB pointers, SG pages, cached per-mode properties, and per-alg private nonce/tag storage, so lifetime and zeroization behavior depend on the exit paths in `nx.c`.
