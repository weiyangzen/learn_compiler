# Research: sources/bpf-next/include/crypto/gf128mul.h

Source group: `group-003713-5d494cc331bb`
Grouped report: `Docs/researches/groups/group-003713-5d494cc331bb_research.md`

## `sources/bpf-next/include/crypto/gf128mul.h`
Purpose: low-level GF(2^128) multiplication utilities for GCM/XTS-style code across several field encodings. Key symbols/config: generic multiply `gf128mul_lle()`, inline multiply-by-`x` helpers for `lle`/`bbe`/`ble`, table-backed `gf128mul_64k` support, and extensive comments on representation conventions. Dependencies/integration: builds on `b128ops.h`, byte order helpers, and slab allocation for table initialization. Risks/study notes: the biggest hazard is representation mismatch (`lle`, `bbe`, `ble` are not interchangeable); the comments are effectively part of the API contract.
