# Research: sources/bpf-next/include/crypto/cryptd.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/cryptd.h`
Purpose: interface to `cryptd`, the software async crypto daemon wrapper for AEAD algorithms. Key symbols/config: `struct cryptd_aead`, alloc/free helpers, child transform access, and `cryptd_aead_queued()`. Dependencies/integration: wraps synchronous or non-queued implementations into per-CPU queued async execution. Risks/study notes: `cryptd_aead_queued()` must be called without CPU migration, indicating per-CPU queue state assumptions.
