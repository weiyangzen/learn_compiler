# Research: sources/bpf-next/lib/crypto/powerpc/ghashp8-ppc.pl

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/powerpc/ghashp8-ppc.pl`
Perlasm generator for PowerISA 2.07 GHASH, producing `gcm_init_p8`, `gcm_gmult_p8`, and `gcm_ghash_p8` using `vpmsumd` carryless multiply and endian-dependent load/store shuffles. It depends on `ppc-xlate.pl` and VSX crypto instructions; key study points are the precomputed 4-entry `htable` layout and the two-phase reduction with `xC2`, while risk lies in endian rewriting and Xi/H table byte-order conventions matching the C wrapper.
