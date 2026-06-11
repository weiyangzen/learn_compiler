# Research: sources/bpf-next/scripts/crypto/gen-hash-testvecs.py

Source group: `group-004184-1744bc0b8453`
Grouped report: `Docs/researches/groups/group-004184-1744bc0b8453_research.md`

## `sources/bpf-next/scripts/crypto/gen-hash-testvecs.py`
- Purpose: generates broad hash/MAC test vectors, including special consolidated stress vectors, for multiple algorithms.
- Important symbols/config: `DATA_LENS` selects representative sizes; `rand_bytes()` is a deterministic LCG shared conceptually with kernel-side tests; local reference implementations exist for `AesCmac`, `Poly1305`, `Ghash`, `Polyval`, and `nh()`.
- Dependencies/integration: uses `hashlib`, `hmac`, `sys`, and `python-cryptography`; output format is C source snippets containing arrays/struct initializers keyed by algorithm-specific constants.
- Risks: custom reference implementations are intentionally simple, so bugs here would poison generated vectors; `print_static_u8_array_definition()` emits `static const u8 {name} = {` without `[]`, relying on callers embedding array declarators in `name`.
- Study notes: algorithm dispatch at file end defines the generated corpus; `sha3` is special-cased to emit SHA3-256 plus SHAKE-derived consolidated vectors, and `sm3` skips HMAC because kernel support is absent.
