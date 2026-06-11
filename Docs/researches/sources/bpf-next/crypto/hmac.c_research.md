# Research: sources/bpf-next/crypto/hmac.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/hmac.c`
- Purpose: implements HMAC as both shash and ahash templates over arbitrary unkeyed hash algorithms. It exports `hmac` and `hmac-shash` templates.
- Important symbols: `hmac_setkey()` and `hmac_setkey_ahash()` build inner/outer pads, hash oversized keys down to digest size, and pre-export initialized inner and outer hash states into `pads[]`; `hmac_finup()` and `hmac_finup_ahash()` perform inner hash finalization followed by outer hash over the inner digest. FIPS mode rejects keys shorter than 112 bits.
- Dependencies/integration: builds on spawn helpers for shash/ahash, import/export state APIs, fallback ahash handling (`crypto_ahash_fb()`), and generic template registration. Underlying algorithms must not themselves require keys.
- Risks/study notes: this file is mostly about state reuse and API adaptation, not HMAC math. Pay attention to `statesize`/`blocksize` assumptions, `export_core`/`import_core` support masking, and async completion path in `hmac_finup_done()`.
