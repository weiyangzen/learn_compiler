# Research: sources/bpf-next/arch/x86/include/asm/local.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/local.h`
- Purpose: x86 implementation of `local_t`, an atomic-long-like type optimized for local/per-CPU style counters.
- Key symbols/config: `local_t`, `LOCAL_INIT`, `local_inc/dec/add/sub`, condition-code helpers like `local_sub_and_test`, `local_add_return`, `local_cmpxchg`, `local_xchg`, `local_add_unless`.
- Dependencies/integration: implemented with x86 asm primitives and `cmpxchg_local`; intended to be lighter than fully locked atomics on x86-64 SMP for local usage.
- Risks: semantics are weaker than globally synchronized atomics; callers must understand these are not generic inter-CPU synchronization primitives.
- Study notes: the main design choice is avoiding `LOCK` where possible. `local_xchg()` explicitly avoids `xchg` due to implied lock cost.
