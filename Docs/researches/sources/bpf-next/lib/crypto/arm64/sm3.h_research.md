# Research: sources/bpf-next/lib/crypto/arm64/sm3.h

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/sm3.h`
- Purpose: arm64 SM3 dispatch wrapper.
- Important symbols/config: static keys `have_neon` and `have_ce`; `sm3_blocks()` selects CE, NEON, or generic; `sm3_mod_init_arch()` probes `ASIMD` and `SM3`.
- Dependencies: SIMD helpers, CPU feature helpers, SM3 assembly entry points.
- Integration role: standard three-tier arm64 hash dispatch: generic, vector fallback, or dedicated instructions.
- Risks: like other wrappers, SIMD safety gates are runtime-sensitive; CE is nested under the NEON-enabled branch.
- Study notes: this mirrors the SHA-256 arm64 policy structure more than SHA-1/SHA-512.
