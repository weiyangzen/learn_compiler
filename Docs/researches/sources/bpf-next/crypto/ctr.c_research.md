# Research: sources/bpf-next/crypto/ctr.c

Source group: `group-000971-9686189d5257`
Grouped report: `Docs/researches/groups/group-000971-9686189d5257_research.md`

## `sources/bpf-next/crypto/ctr.c`
- Purpose: implements the `ctr` skcipher template and the `rfc3686` wrapper, turning a block cipher or stream-style CTR child into counter-mode encryption/decryption.
- Important symbols/configuration: `crypto_ctr_crypt*()` handle blockwise walk processing and tail bytes; `crypto_ctr_create()` requires child blocksize `>= 4` and divisible by 4, then exposes stream semantics with `cra_blocksize = 1`; RFC3686 state is `crypto_rfc3686_ctx` plus request-local counter block assembly in `crypto_rfc3686_crypt()`.
- Dependencies/integration: uses simple-cipher/skcipher template infrastructure, `skcipher_walk`, `crypto_inc()`, spawned child skciphers, and template registration via `crypto_register_templates()` for `"ctr"` and `"rfc3686"`.
- Risks/study notes: RFC3686 appends nonce bytes to the user key and hardcodes initial counter `1`; alignment-sensitive request context sizing is manual; correctness hinges on child semantics (`ctr` expects block cipher, `rfc3686` expects a 16-byte-IV stream cipher child); read `crypto_ctr_create()` and `crypto_rfc3686_create()` together to see the two layering styles.
