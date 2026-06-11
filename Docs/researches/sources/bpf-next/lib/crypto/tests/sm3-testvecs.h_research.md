# Research: sources/bpf-next/lib/crypto/tests/sm3-testvecs.h

Source group: `group-003966-7dfcc1f38a3b`
Grouped report: `Docs/researches/groups/group-003966-7dfcc1f38a3b_research.md`

## `sources/bpf-next/lib/crypto/tests/sm3-testvecs.h`
- Purpose: generated SM3 digest vectors and a consolidated digest oracle.
- Important symbols: `hash_testvecs[]` and `hash_testvec_consolidated`; no HMAC consolidated vector is present in the visible file.
- Dependencies/integration: depends on `SM3_DIGEST_SIZE`; consumed by `sm3_kunit.c`.
- Integration role: supplies the shared hash template with the same progression of boundary-sensitive lengths used for the SHA-family headers.
- Risks/study notes: absence of HMAC symbols suggests the SM3 template instantiation here is hash-only. The generated-header naming pattern still assumes isolated inclusion.
