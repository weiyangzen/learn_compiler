# Research: sources/bpf-next/crypto/sha3.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/sha3.c`
Purpose: shash wrappers for SHA3-224/256/384/512. Important symbols: per-variant `init` and one-shot `digest` entry points, shared `crypto_sha3_update/final`, and simple `export_core/import_core` that memcpy the full `sha3_ctx`. Dependencies: `crypto/sha3.h` library helpers and shash API. Integration role: minimal adapter layer exposing four SHA-3 algorithms with `-lib` driver names. Risks/study notes: only core import/export are implemented, not the bytecount-normalizing full-state format used by SHA-1/SHA-2/MD5 wrappers.
