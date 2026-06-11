# Research: sources/bpf-next/lib/raid/xor/tests/xor_kunit.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/tests/xor_kunit.c`
- KUnit coverage for the XOR library: compares `xor_gen()` against a byte-wise reference across random buffer counts, lengths, and alignments.
- Key test controls are `XOR_KUNIT_SEED`, `XOR_KUNIT_MAX_BYTES`, `XOR_KUNIT_MAX_BUFFERS`, and `XOR_KUNIT_NUM_TEST_ITERS`; `vmalloc()` plus guard pages help catch overreads, including in assembly backends. Risk/study note: lengths are rounded to 512 and alignments to 64 to match the core API contract rather than testing unsupported inputs.
