# Research: sources/bpf-next/crypto/md4.c

Source group: `group-000973-646696b157fc`
Grouped report: `Docs/researches/groups/group-000973-646696b157fc_research.md`

## `sources/bpf-next/crypto/md4.c`
Purpose: standalone generic MD4 shash implementation. Important symbols: `md4_transform()` implements all 48 rounds via `ROUND1/2/3`, `md4_update()` accumulates 64-byte blocks, and `md4_final()` applies MD padding and outputs 16-byte digest. Dependencies: shash API and endian conversion helpers. Integration role: registers `"md4"` / `"md4-generic"` for legacy consumers. Risks/study notes: manual bit-twiddling and endian conversion are easy audit hotspots; context is zeroed in `final()`, which is good for reuse hygiene.
