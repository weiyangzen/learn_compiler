# Research: sources/bpf-next/tools/testing/selftests/vDSO/vdso_test_chacha.c

Source group: `group-004674-4264fa513ac2`
Grouped report: `Docs/researches/groups/group-004674-4264fa513ac2_research.md`

## `sources/bpf-next/tools/testing/selftests/vDSO/vdso_test_chacha.c`
Purpose: correctness test for arch-specific vDSO/nostack ChaCha20 block generation helpers used by vgetrandom. Important symbols: portable `reference_chacha20_blocks()`, weak fallback `__arch_chacha20_blocks_nostack()` that skips if missing, CPU capability gates on some architectures, and trials that compare split/non-split generation plus counter rollover behavior. Integration role: validates the arch assembly implementation included via `vgetrandom-chacha.S`. Risks/study notes: not a performance benchmark; it is a high-volume deterministic equivalence test that will fail hard on any output/counter mismatch.
