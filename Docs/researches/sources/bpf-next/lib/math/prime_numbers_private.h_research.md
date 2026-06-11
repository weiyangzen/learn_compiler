# Research: sources/bpf-next/lib/math/prime_numbers_private.h

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/prime_numbers_private.h`
- Purpose: private shared definitions for the prime-number implementation and its tests.
- Important symbols/configuration: `struct primes` contains RCU header, `last`, `sz`, and a flexible-array bitmap; under `CONFIG_PRIME_NUMBERS_KUNIT_TEST`, exposes `primes_fn`, `with_primes()`, and `slow_is_prime_number()`.
- Integration role: internal contract between `prime_numbers.c` and `prime_numbers_kunit.c`.
- Risks/study notes: this header is intentionally not a public API; test-only declarations are config-gated.
