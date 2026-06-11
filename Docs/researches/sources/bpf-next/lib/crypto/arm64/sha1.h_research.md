# Research: sources/bpf-next/lib/crypto/arm64/sha1.h

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/sha1.h`
- Purpose: arm64 SHA-1 dispatch wrapper.
- Important symbols/config: static key `have_ce`; `sha1_blocks()` picks CE or generic; `sha1_mod_init_arch()` probes the `SHA1` CPU feature.
- Dependencies: `<asm/simd.h>`, `<linux/cpufeature.h>`.
- Integration role: single decision point for arm64 SHA-1 acceleration.
- Risks: unlike arm32 there is no NEON-only middle tier; performance falls straight back to generic when SHA1 instructions or SIMD usability are unavailable.
- Study notes: the policy is simpler than most other hash headers because there is only one accelerated backend.
