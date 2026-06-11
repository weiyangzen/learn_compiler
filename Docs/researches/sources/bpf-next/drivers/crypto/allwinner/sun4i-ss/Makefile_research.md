# Research: sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/Makefile

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/Makefile`
- Purpose: Build recipe for the Sun4i Security System driver.
- Important symbols/config: always includes `sun4i-ss-core.o`, `...-hash.o`, `...-cipher.o`; conditionally adds `sun4i-ss-prng.o` under `CONFIG_CRYPTO_DEV_SUN4I_SS_PRNG`.
- Dependencies: tied to `CONFIG_CRYPTO_DEV_SUN4I_SS`.
- Integration role: defines the compilation unit split between registration/core, hash, cipher, and optional RNG support.
- Risks/study notes: PRNG support is optional at build time, so `sun4i_ss_ctx.seed` and RNG registration are config-guarded elsewhere.
