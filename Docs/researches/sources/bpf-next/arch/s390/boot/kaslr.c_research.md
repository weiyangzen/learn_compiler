# Research: sources/bpf-next/arch/s390/boot/kaslr.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/kaslr.c`
- Purpose: provides early randomness and random placement selection for s390 boot-time KASLR.
- Important symbols: `check_prng()` probes CPACF PRNG capabilities and selects `PRNG_MODE_TRNG`, `SHA512`, or `TDES`; `get_random(limit, &value)` seeds/generates one `unsigned long`; `randomize_within_range()` enumerates valid aligned holes below `physmem_alloc_pos`; `iterate_valid_positions()` counts or resolves candidate slots while excluding reserved ranges.
- Dependencies/integration: depends on CPACF (`cpacf_query_func`, `cpacf_trng`, `cpacf_prno`, `cpacf_kmc`), TOD clock, `physmem_info.reserved[]`, and `for_each_physmem_usable_range`; used by `startup.c` to choose randomized physical and virtual placements.
- Risks/study notes: `get_random()` returns modulo `limit`, so placement selection is slightly biased unless `limit` divides RNG range; TDES fallback is entropy-light compared with TRNG/PRNO and is primarily a compatibility path.
