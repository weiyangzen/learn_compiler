# Research: sources/bpf-next/crypto/hctr2.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/hctr2.c`
- Purpose: implements HCTR2 as a length-preserving skcipher template. It composes a block cipher plus `xctr(blockcipher)` and POLYVAL to provide `hctr2(blockcipher)` and `hctr2_base(xctr_name, polyval_name)`.
- Important symbols: `hctr2_tfm_ctx` stores spawned blockcipher/XCTR handles, precomputed POLYVAL key, tweak-length hash prefixes, and `L = E_K(1)`; `hctr2_hash_tweaklens()` precomputes the initial POLYVAL state for the only supported tweak size (`TWEAK_SIZE = 32`); `hctr2_crypt()` implements the HCTR2 transform over the first block and bulk part, then uses child XCTR for the remaining bytes.
- Dependencies/integration: depends on `crypto/internal/cipher.h`, `crypto/internal/skcipher.h`, scatterwalk/sg iterators, and POLYVAL helpers. Template creation validates that the spawned skcipher is `xctr(...)` and that the underlying block cipher has 16-byte blocks.
- Risks/study notes: request layout is subtle because `struct hctr2_request_ctx` overlays POLYVAL context and skcipher request state in a union and reqsize is computed manually. Length-preserving modes are easy to break on edge conditions; note the explicit minimum-length check and the special handling of a partial final block via POLYVAL padding.
