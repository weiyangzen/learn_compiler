# Research: sources/bpf-next/arch/x86/include/asm/archrandom.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/archrandom.h`
- Purpose: exposes direct x86 hardware RNG interfaces for `RDRAND` and `RDSEED`.
- Important symbols: `RDRAND_RETRY_LOOPS`, `rdrand_long()`, `rdseed_long()`, `arch_get_random_longs()`, `arch_get_random_seed_longs()`, `x86_init_rdrand()`.
- Dependencies/integration: gated by `static_cpu_has(X86_FEATURE_RDRAND/RDSEED)` and used by higher-level random code if arch hooks are enabled.
- Risks/study notes: `rdrand_long()` retries up to 10 times but `rdseed_long()` does not; callers only get one machine word per success, so higher-level batching logic lives elsewhere.
