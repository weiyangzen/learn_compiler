# Research: sources/bpf-next/lib/xz/xz_lzma2.h

Source group: `group-003988-7d48385165d9`
Grouped report: `Docs/researches/groups/group-003988-7d48385165d9_research.md`

## `sources/bpf-next/lib/xz/xz_lzma2.h`
- Purpose: shared LZMA/LZMA2 constants, enums, inline state transitions, and model sizes used by the decoder core.
- Important symbols: range coder constants (`RC_*`), `enum lzma_state` with helpers `lzma_state_literal/match/long_rep/short_rep/is_literal`, literal and match length constants, distance slot/alignment constants, `lzma_get_dist_state()`, `PROBS_TOTAL`.
- Dependencies/config: standalone header included by `xz_dec_lzma2.c`.
- Integration role: formalizes the probability-model geometry and state machine for the LZMA decoder implementation.
- Risks: these constants are algorithm-defining; accidental changes would silently corrupt decoding.
- Study notes: treat this as the decoder’s vocabulary sheet. It is the quickest way to understand array sizes and state transitions in `xz_dec_lzma2.c`.
