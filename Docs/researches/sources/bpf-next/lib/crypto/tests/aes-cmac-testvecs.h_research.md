# Research: sources/bpf-next/lib/crypto/tests/aes-cmac-testvecs.h

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/tests/aes-cmac-testvecs.h`
- Purpose: generated deterministic AES-CMAC digest vectors for many message lengths plus a consolidated digest.
- Important symbols: `hash_testvecs[]` and `hash_testvec_consolidated`.
- Dependencies/integration: consumed by `aes_cbc_macs_kunit.c` via the generic hash test template.
- Risks: generated-data file has no self-description beyond the generation comment; test meaning depends on template conventions.
- Study notes: the length coverage intentionally hits boundaries around 16-byte AES blocks and larger streaming sizes.
