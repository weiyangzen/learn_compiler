# Research: sources/bpf-next/tools/testing/selftests/bpf/bpf_rand.h

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bpf_rand.h`
- Purpose: test-side pseudo-random helpers for generating masked 64-bit values with varied bit patterns.
- Important symbols: `bpf_rand_mask()`, generated `bpf_rand_u{8..64}()`, `bpf_semi_rand_init()`, and `bpf_semi_rand_get()` with its 39-case pattern switch.
- Dependencies/integration: standard C `rand()/srand()/time()` only; this is userspace support code, not BPF-runtime randomness.
- Risks/study notes: randomness quality is intentionally weak and shape-biased toward verifier-interesting edge patterns rather than uniform distribution.
