# Research: sources/bpf-next/lib/crypto/arm/curve25519-core.S

Source group: `group-003959-4bf73b08888a`
Grouped report: `Docs/researches/groups/group-003959-4bf73b08888a_research.md`

## `sources/bpf-next/lib/crypto/arm/curve25519-core.S`
Large NEON assembly implementation of Curve25519 scalar multiplication exposed as `curve25519_neon(out, secret, basepoint)`. The code clamps the scalar, loads the point into a limb representation, performs the Montgomery ladder and field arithmetic with many NEON vector operations plus stack scratch, then serializes the result back to 32 bytes. Dependencies are NEON, the exact input/output buffer ABI, and higher-level dispatch in `curve25519.h`. Risks are very high complexity, no obvious local abstractions, and extreme sensitivity to limb representation/carry propagation; this is a file to study alongside known Curve25519 formulas, not in isolation.
