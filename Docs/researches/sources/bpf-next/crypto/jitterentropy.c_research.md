# Research: sources/bpf-next/crypto/jitterentropy.c

Source group: `group-000972-f8757d00ae73`
Grouped report: `Docs/researches/groups/group-000972-f8757d00ae73_research.md`

## `sources/bpf-next/crypto/jitterentropy.c`
- Purpose: standalone, no-optimization CPU-jitter entropy collector core used by the kernel wrapper. It implements timing-delta collection, memory-access noise, SHA3-based conditioning, and SP800-90B-style health tests.
- Important symbols: `struct rand_data` carries entropy pool state, noise-source config, APT/RCT counters, and failure flags; `jent_apt_*()` and `jent_rct_insert()` implement adaptive proportion and repetition-count tests; `jent_measure_jitter()` is the per-sample core; `jent_gen_entropy()` gathers enough non-stuck deltas to fill the conditioned pool; `jent_read_entropy()` exposes bytes and translates intermittent/permanent failures to `-2/-3`.
- Dependencies/integration: uses external hooks declared in `jitterentropy.h` for timing, allocation, SHA3 conditioning, and optional sample export. It reads `fips_enabled` to decide whether health tests are enforced.
- Risks/study notes: the `#error` on `__OPTIMIZE__` is ABI/build-critical; this file must be compiled without optimization. The health-test logic is dense and policy-sensitive; if studying correctness, focus on `jent_stuck()`, `jent_health_failure()`, and the startup validation in `jent_entropy_init()`.
