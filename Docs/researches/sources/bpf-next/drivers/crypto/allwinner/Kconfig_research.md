# Research: sources/bpf-next/drivers/crypto/allwinner/Kconfig

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/Kconfig`
- Purpose: Allwinner-specific crypto Kconfig menu for the Sun4i security system and Sun8i CE/SS engines plus optional debug/hash/PRNG/TRNG features.
- Important symbols/config: umbrella `CRYPTO_DEV_ALLWINNER`; feature flags `CRYPTO_DEV_SUN4I_SS`, `CRYPTO_DEV_SUN8I_CE`, `CRYPTO_DEV_SUN8I_SS`; optional `*_DEBUG`, `*_HASH`, `*_PRNG`, `*_TRNG`.
- Dependencies: mostly `ARCH_SUNXI`, `PM`, and the umbrella symbol; many entries `select` CryptoAPI algorithms and `CRYPTO_ENGINE`.
- Integration role: this is the entry point for enabling the Allwinner drivers compiled by the subsequent Makefiles.
- Risks/study notes: several options are boolean subfeatures of a tristate parent, so feature granularity differs between driver families; help text is the clearest source here for supported algorithms per engine generation.
