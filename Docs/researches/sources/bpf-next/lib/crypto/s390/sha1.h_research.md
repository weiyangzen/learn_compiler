# Research: sources/bpf-next/lib/crypto/s390/sha1.h

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/s390/sha1.h`
- Purpose: s390 SHA-1 block compression dispatch via CPACF.
- Important symbols/config: static key `have_cpacf_sha1`; `sha1_blocks()` chooses `cpacf_kimd(CPACF_KIMD_SHA_1, ...)` or `sha1_blocks_generic()`.
- Dependencies/integration: included from generic `lib/crypto/sha1.c` when `CONFIG_CRYPTO_LIB_SHA1_ARCH` is enabled; init hook is `sha1_mod_init_arch()`.
- Risks: assumes `sha1_block_state` layout matches CPACF expectations; no partial-block handling here, only full blocks.
- Study notes: runtime gating uses both `S390_CPU_FEATURE_MSA` and CPACF function query.
