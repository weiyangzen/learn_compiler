# Research: sources/bpf-next/arch/x86/kernel/cpu/rdrand.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/rdrand.c`
- Purpose: boot-time sanity check for `RDRAND`, with automatic disabling if behavior looks broken.
- Important symbols: `x86_init_rdrand()`, constants `SAMPLES = 8` and `MIN_CHANGE = 5`.
- Dependencies/integration: uses `rdrand_long()`, feature bits `X86_FEATURE_RDRAND` / `RDSEED`, and mutates the CPU capability set on failure.
- Risks/study notes: heuristic check is intentionally simple; it can only sample liveness/change, not statistical quality. Failure disables both `RDRAND` and `RDSEED`, so the fallback path affects all in-kernel randomness consumers that key off those caps.
