# Research: sources/bpf-next/lib/crypto/powerpc/sha256-spe-asm.S

Source group: `group-003963-33fc6fa3f62c`
Grouped report: `Docs/researches/groups/group-003963-33fc6fa3f62c_research.md`

## `sources/bpf-next/lib/crypto/powerpc/sha256-spe-asm.S`
SPE SHA-256 compressor `ppc_spe_sha256_transform`, with macros `R_LOAD_W` and `R_CALC_W` interleaving round execution and schedule expansion using SPE vector ops and an in-file `PPC_SPE_SHA256_K` table. It depends on SPE save/restore discipline and endian-aware data loads; risks are similar to the SHA-1 SPE path but amplified by more complex schedule math and control flow around `CMP_KC_LOOP`.
