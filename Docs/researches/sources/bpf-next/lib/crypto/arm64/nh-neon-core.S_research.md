# Research: sources/bpf-next/lib/crypto/arm64/nh-neon-core.S

Source group: `group-003960-0321e2f1785a`
Grouped report: `Docs/researches/groups/group-003960-0321e2f1785a_research.md`

## `sources/bpf-next/lib/crypto/arm64/nh-neon-core.S`
- Purpose: NEON implementation of NH, the universal hash used in Adiantum/HPolyC contexts.
- Important symbols: exported `nh_neon`; `_nh_stride` macro performs one 16-byte stride across four passes in parallel.
- Dependencies/config: assumes `message_len % 16 == 0`; no runtime checks inside assembly.
- Integration role: optional fast path called from `nh.h` for sufficiently large messages.
- Risks: correctness depends on the caller guaranteeing alignment/length semantics described in the comment; no slow-path handling for short or mis-sized buffers here.
- Study notes: the four-pass accumulation (`PASS0_SUMS`..`PASS3_SUMS`) mirrors NH’s multi-pass design and lets one message word feed several keyed products at once.
