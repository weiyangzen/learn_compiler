# Research: sources/bpf-next/lib/crypto/tests/Kconfig

Source group: `group-003964-a6c612b79993`
Grouped report: `Docs/researches/groups/group-003964-a6c612b79993_research.md`

## `sources/bpf-next/lib/crypto/tests/Kconfig`
- Purpose: Kconfig menu entries for crypto-library KUnit tests and optional benchmarks.
- Important symbols/config: per-algorithm `CRYPTO_LIB_*_KUNIT_TEST` options, `CRYPTO_LIB_ENABLE_ALL_FOR_KUNIT`, internal visibility flag `CRYPTO_LIB_BENCHMARK_VISIBLE`, and benchmark toggle `CRYPTO_LIB_BENCHMARK`.
- Dependencies/integration: test options depend on `KUNIT` and the corresponding crypto library option; some select benchmark visibility rather than benchmarks directly.
- Risks: enabling `CRYPTO_LIB_ENABLE_ALL_FOR_KUNIT` forces broad crypto code build coverage; benchmark option increases runtime and log volume.
- Study notes: naming preserves existing subsystem conventions, e.g. one SHA256 option covers SHA-224 too.
