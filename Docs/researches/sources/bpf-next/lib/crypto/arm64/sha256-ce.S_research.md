# Research: sources/bpf-next/lib/crypto/arm64/sha256-ce.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/sha256-ce.S`
- Purpose: arm64 SHA-224/256 CE backend plus a specialized two-message finalization helper.
- Important symbols: `sha256_ce_transform`; `load_round_constants`; `do_4rounds_2x`/`do_16rounds_2x`; exported `sha256_ce_finup2x`; static asserts in the header depend on `OFFSETOF_*` constants here.
- Dependencies/config: requires `.arch armv8-a+crypto`; uses a `.rodata` round-constant table.
- Integration role: main accelerated block transform for SHA-256 and an extra high-level helper for hashing two equally-sized messages in parallel during finalization.
- Risks: `sha256_ce_finup2x` has strict preconditions (`len >= 64`, same length for both messages, context layout fixed) and uses careful padding/state duplication logic. Any struct layout drift would break it.
- Study notes: the finup2x routine is more than a block transform; it includes message tail handling and digest emission for two streams interleaved.
