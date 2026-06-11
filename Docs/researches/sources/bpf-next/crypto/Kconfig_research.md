# Research: sources/bpf-next/crypto/Kconfig

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/Kconfig`
Defines the kernel crypto subsystem feature matrix. `menuconfig CRYPTO` gates the whole tree, then subdivides core helpers, public-key crypto, block ciphers, modes, AEADs, hashes/MACs, CRCs, compression, RNG, and AF_ALG userspace interfaces.

Important symbols are the type-enabling layers (`CRYPTO_ALGAPI*`, `CRYPTO_AEAD*`, `CRYPTO_SKCIPHER*`, `CRYPTO_HASH*`, `CRYPTO_AKCIPHER*`, `CRYPTO_KPP*`, `CRYPTO_ACOMP*`) and manager/self-test knobs (`CRYPTO_MANAGER*`, `CRYPTO_SELFTESTS`, `CRYPTO_FIPS`). Many leaf algorithms select framework pieces rather than depending on them directly, so enablement cascades through `select`.

Integration role: this file is the top-level contract between users, architecture-specific accelerators, generic implementations, and userspace interfaces. It also pulls in arch crypto Kconfigs, driver Kconfigs, asymmetric key support, certs, and Kerberos crypto.

Risks/study notes: `select` chains are dense, so small config changes can implicitly enable large parts of the stack. FIPS mode is tightly constrained by DRBG, self-tests, and module signature state. Obsolete algorithm exposure is intentionally fenced behind `CRYPTO_USER_API_ENABLE_OBSOLETE`, which matters for AF_ALG compatibility versus internal kernel use.
