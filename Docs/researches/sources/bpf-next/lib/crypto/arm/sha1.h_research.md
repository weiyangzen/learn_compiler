# Research: sources/bpf-next/lib/crypto/arm/sha1.h

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm/sha1.h`
- Purpose: arch dispatch layer for SHA-1 on arm32.
- Important symbols/config: static keys `have_neon` and `have_ce`; `sha1_blocks()` chooses `sha1_ce_transform`, `sha1_transform_neon`, or `sha1_block_data_order`; `sha1_mod_init_arch()` probes `elf_hwcap`/`elf_hwcap2` for `HWCAP_NEON` and `HWCAP2_SHA1`.
- Dependencies: `<asm/simd.h>` for `may_use_simd()` and `scoped_ksimd()`.
- Integration role: central policy point that gates all accelerated SHA-1 use on both CPU capability and kernel SIMD safety.
- Risks: acceleration is completely disabled without `CONFIG_KERNEL_MODE_NEON`; correctness also depends on callers entering paths where SIMD is allowed.
- Study notes: the nested static-key check makes CE a sub-feature of NEON here; CE is only reached inside the NEON-capable branch.
