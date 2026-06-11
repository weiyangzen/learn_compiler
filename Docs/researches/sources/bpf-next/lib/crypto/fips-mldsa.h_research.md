# Research: sources/bpf-next/lib/crypto/fips-mldsa.h

Source group: `group-003961-bc2fe1ffc320`
Grouped report: `Docs/researches/groups/group-003961-bc2fe1ffc320_research.md`

## `sources/bpf-next/lib/crypto/fips-mldsa.h`
- Purpose: embedded ML-DSA-65 FIPS self-test vectors: signature, public key, and message.
- Important symbols/config: `fips_test_mldsa65_signature`, `fips_test_mldsa65_public_key`, `fips_test_mldsa65_message`, all `__initconst __maybe_unused`.
- Dependencies/integration: included by `mldsa.c` when `CONFIG_CRYPTO_FIPS` self-test is enabled.
- Risks/study notes: pure data header; maintenance risk is vector drift if algorithm encoding changes elsewhere.
