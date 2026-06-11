# Research: sources/bpf-next/arch/powerpc/crypto/ghashp10-ppc.pl

Source group: `group-000810-e75e84fb258d`
Grouped report: `Docs/researches/groups/group-000810-e75e84fb258d_research.md`

## `sources/bpf-next/arch/powerpc/crypto/ghashp10-ppc.pl`
Purpose: Perl generator for POWER8+/PowerISA 2.07 GHASH/GCM helper assembly.

Important symbols/configuration: Emits `.gcm_init_p10`, `.gcm_init_htable`, `.gcm_gmult_p10`, `.gcm_ghash_p10`. `$flavour` controls 32/64-bit ABI and LE/BE rewrite. `gcm_init_htable` precomputes H, H², H³, H⁴ table fragments using `vpmsumd`.

Dependencies: Uses `ppc-xlate.pl`; relies on vector polynomial multiply-sum instructions and VSX unaligned memory ops.

Integration role: Backend for GCM authentication on PowerPC crypto paths, separating table generation from multiply/hash fast paths.

Risks: Endian conversion is hidden behind `le?` rewrite markers, so reasoning directly from the template can be misleading. Table layout offsets (`0x10`, `0x20`, … `0xc0`) are ABI-relevant and must match C/assembly callers exactly.

Study notes: `gcm_init_p10` builds the minimal table; `gcm_init_htable` extends it for multi-power precomputation; `gmult` handles one Xi multiply; `ghash` streams 16-byte blocks.
