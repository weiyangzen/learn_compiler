# Research: sources/bpf-next/lib/crypto/tests/mldsa-testvecs.h

Source group: `group-003965-48a4877fc571`
Grouped report: `Docs/researches/groups/group-003965-48a4877fc571_research.md`

## `sources/bpf-next/lib/crypto/tests/mldsa-testvecs.h`
- Purpose: static ML-DSA verification vectors for the three parameter sets `MLDSA44`, `MLDSA65`, and `MLDSA87`.
- Important symbols: `struct mldsa_testvector`, `mldsa44_testvector`, `mldsa65_testvector`, `mldsa87_testvector`; fields are `alg`, lengths, and pointers to embedded compound-literal byte arrays for `sig`, `msg`, `pk`.
- Dependencies: `enum mldsa_alg` and `MLDSA*_PUBLIC_KEY_SIZE` / `MLDSA*_SIGNATURE_SIZE` macros must come from the includer.
- Integration role: feeds `mldsa_kunit.c` with one known-good signature/public-key/message triple per parameter set.
- Risks: these are massive static objects embedded in the TU; any encoding/layout mistake in one literal is hard to audit manually.
- Study notes: the header is verification-only; no secret keys or signing paths are exercised, and the comment says vectors were extracted from leancrypto.
