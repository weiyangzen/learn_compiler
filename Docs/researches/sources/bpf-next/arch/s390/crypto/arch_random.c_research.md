# Research: sources/bpf-next/arch/s390/crypto/arch_random.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/crypto/arch_random.c`
- Purpose: exposes arch-random availability state and a usage counter.
- Important symbols: `DEFINE_STATIC_KEY_FALSE(s390_arch_random_available)`, exported `atomic64_t s390_arch_random_counter`.
- Dependencies/integration: consumed by higher-level arch random infrastructure elsewhere.
- Risks/study notes: this file only defines state; no generation path is present here.
