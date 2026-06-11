# Research: sources/bpf-next/arch/s390/crypto/Kconfig

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/crypto/Kconfig`
- Purpose: Kconfig menu for s390 accelerated crypto algorithms.
- Important symbols/configuration: `CRYPTO_AES_S390` and `CRYPTO_HMAC_S390` tristates; `CRYPTO_AES_S390` selects `CRYPTO_SKCIPHER`, `CRYPTO_HMAC_S390` selects `CRYPTO_HASH`.
- Dependencies/integration: gates module/object inclusion in `arch/s390/crypto/Makefile`; help text documents hardware generation support levels for AES modes.
- Risks/study notes: this subset omits configs for `PAES`, `PHMAC`, and `S390_PRNG`, implying those symbols are declared elsewhere.
