# Research: sources/bpf-next/include/crypto/gf128hash.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/gf128hash.h`
Purpose: prepared-key and streaming-context API for GHASH and POLYVAL over GF(2^128). Key symbols/config: `polyval_elem`, `ghash_key`, `polyval_key`, `ghash_ctx`, `polyval_ctx`, key preparation helpers, init/import/export helpers, update/final APIs, and one-shot wrappers. Dependencies/integration: depends on `ghash.h` constants and carries arch-specific prepared-key layouts for optimized implementations. Risks/study notes: GHASH and POLYVAL use different bit/byte conventions; the header stores GHASH accumulators internally in POLYVAL format for implementation convenience, so conversions are part of the hidden contract.
