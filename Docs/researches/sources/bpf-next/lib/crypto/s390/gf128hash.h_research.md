# Research: sources/bpf-next/lib/crypto/s390/gf128hash.h

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/s390/gf128hash.h`
- Purpose: s390 GHASH acceleration using CPACF `KIMD_GHASH`, with generic fallback.
- Important symbols/config: static key `have_cpacf_ghash`; `ghash_preparekey_arch()`, `ghash_blocks_arch()`, `gf128hash_mod_init_arch()`.
- Dependencies/integration: depends on `<asm/cpacf.h>`, CPU feature probing, and generic helpers `ghash_key_to_polyval()`, `polyval_acc_to_ghash()`, `ghash_acc_to_polyval()`, `ghash_blocks_generic()`.
- Risks: accelerated path requires format conversion between POLYVAL and GHASH conventions and temporary combined `{acc,key}` buffer; bugs would be endian/layout sensitive.
- Study notes: key prep stores both fallback-friendly POLYVAL form and raw GHASH form so runtime dispatch is cheap.
