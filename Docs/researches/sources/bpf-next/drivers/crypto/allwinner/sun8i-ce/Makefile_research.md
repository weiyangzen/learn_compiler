# Research: sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/Makefile

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun8i-ce/Makefile`
- Purpose: Build recipe for the Sun8i Crypto Engine driver.
- Important symbols/config: always includes `sun8i-ce-core.o` and `sun8i-ce-cipher.o`; conditionally adds hash, PRNG, and TRNG objects.
- Dependencies: `CONFIG_CRYPTO_DEV_SUN8I_CE` and its feature suboptions.
- Integration role: shows Sun8i CE is modularized similarly to Sun4i SS but with more optional hardware blocks.
- Risks/study notes: feature split hints that cipher support is baseline while hash/RNG support are variant or optional extensions.
