# Research: sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-prng.c

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/allwinner/sun4i-ss/sun4i-ss-prng.c`
- Purpose: Optional Sun4i SS PRNG backend implementing CryptoAPI RNG `seed` and `generate`.
- Important symbols/config: `sun4i_ss_prng_seed()` copies caller seed into `ss->seed`; `sun4i_ss_prng_generate()` programs PRNG mode, writes the current seed into key registers, reads output blocks from TX FIFO, then refreshes the seed from hardware key registers.
- Dependencies: runtime PM, shared SS spinlock, RNG algorithm registration from core.
- Integration role: adds a `stdrng` provider when `CONFIG_CRYPTO_DEV_SUN4I_SS_PRNG` is enabled.
- Risks/study notes: only full 32-bit words are emitted (`todo = (dlen / 4) * 4`), so visible code ignores tail bytes; seed material persists in `ss->seed` and is updated in place.
