# Research: sources/bpf-next/arch/x86/crypto/Kconfig

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/crypto/Kconfig`
Purpose: Kconfig menu declaring x86-accelerated crypto algorithm options and their feature/dependency graph.

Important symbols/configuration: options for AES-NI, Blowfish, Camellia, CAST5/6, Serpent, SM4, Twofish, ARIA, and AEGIS-128 backends, with `depends on`, `select`, and `imply` relationships. Notable here are `CRYPTO_AES_NI_INTEL` and `CRYPTO_AEGIS128_AESNI_SSE2`, which map to the assembly/glue files shown later.

Dependencies: Kconfig selects core crypto framework pieces (`CRYPTO_AEAD`, `CRYPTO_SKCIPHER`, `CRYPTO_LIB_AES`, etc.) and architecture constraints like `64BIT`.

Integration role: build-time feature gate for x86 crypto backends; controls whether the Makefile emits the corresponding objects.

Risks: `select`/`imply` combinations influence transitive build inclusion and can surprise when reasoning about minimal configs. Help text documents ISA prerequisites but enforcement is still partly in runtime CPU checks in module init code.

Study notes: use this with `arch/x86/crypto/Makefile` to map config symbol -> built object set.
