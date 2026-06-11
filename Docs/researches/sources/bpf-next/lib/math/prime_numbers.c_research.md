# Research: sources/bpf-next/lib/math/prime_numbers.c

Source group: `group-003978-c094cf751f66`
Grouped report: `Docs/researches/groups/group-003978-c094cf751f66_research.md`

## `sources/bpf-next/lib/math/prime_numbers.c`
- Purpose: prime-number cache and query library with optional KUnit-only visibility helpers.
- Important symbols/configuration: bootstraps from architecture-sized `small_primes`; global RCU-protected `primes` cache expands via `expand_to_next_prime()` using a Sieve of Eratosthenes bitmap; exported APIs are `next_prime_number()` and `is_prime_number()`.
- Dependencies: RCU, mutex, bitmaps, slab allocation, `int_sqrt()`, and private struct definition from `prime_numbers_private.h`.
- Integration role: shared numeric helper, with test mode exposing `with_primes()` and `slow_is_prime_number()` when `CONFIG_PRIME_NUMBERS_KUNIT_TEST` is enabled.
- Risks/study notes: expansion can fail and silently degrade to slow trial division; cache growth is monotonic until module exit cleanup; `ULONG_MAX` is used as the terminal sentinel in the slow path.
