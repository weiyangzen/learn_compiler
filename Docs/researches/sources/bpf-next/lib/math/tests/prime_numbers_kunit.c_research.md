# Research: sources/bpf-next/lib/math/tests/prime_numbers_kunit.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/tests/prime_numbers_kunit.c`
- Purpose: KUnit coverage for prime cache behavior by comparing fast and slow primality checks and verifying `next_prime_number()` sequencing.
- Important symbols/configuration: `prime_numbers_test()` iterates up to `65536`; `suite_exit` dumps cache state through test-only `with_primes()`.
- Dependencies: KUnit, public prime API, and the private test header.
- Integration role: validates cache-backed results against the slow reference implementation exposed only in KUnit builds.
- Risks/study notes: test inspects internal cache shape only at suite exit; it does not directly force memory-allocation failure fallback paths.
