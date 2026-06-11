# Research: sources/bpf-next/lib/crc/tests/crc_kunit.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/tests/crc_kunit.c`
- Purpose: randomized KUnit verification and optional benchmarking for CRC7, CRC16, CRC-T10DIF, CRC32/CRC32C, and CRC64 variants.
- Key symbols: `struct crc_variant`, reference implementation `crc_ref()`, suite lifecycle `crc_suite_init/exit()`, randomized `crc_test()`, interrupt-context checker `crc_interrupt_context_test()`, benchmark helper `crc_benchmark()`, and per-algorithm wrapper/test/benchmark cases.
- Risks/study notes: tests intentionally allocate with `vmalloc()` and a guard page to catch overreads, including in assembly backends. The suite validates both functional correctness and concurrent use across task/softirq/hardirq contexts, which is especially relevant for SIMD/static-key optimized paths.
