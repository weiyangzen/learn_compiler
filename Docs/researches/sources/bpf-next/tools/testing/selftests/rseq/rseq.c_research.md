# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq.c

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq.c`
- Purpose: runtime support library for userspace rseq registration, libc coexistence, TLS storage, feature-size negotiation, and fallback CPU/node queries.
- Important symbols/config: weak libc symbols `__rseq_offset/__rseq_size/__rseq_flags`, globals `rseq_offset`, `rseq_size`, `rseq_flags`, `rseq_ownership`, TLS storage `__thread union rseq_tls __rseq`, constructor `rseq_init`, destructor `rseq_exit`, and registration helpers `__rseq_register_current_thread`, `rseq_unregister_current_thread`, `rseq_available`.
- Dependencies/integration: central implementation behind `rseq.h`. Uses `getauxval(AT_RSEQ_ALIGN/AT_RSEQ_FEATURE_SIZE)` to reconcile kernel feature size with glibc-exposed size. `rseq_init` decides whether libc owns registration or this library manages it directly.
- Risks: constructor-time symbol probing via `dlsym(RTLD_NEXT, ...)` is subtle; mixed libc/kernel feature sizes are normalized with special cases for historical 20-byte vs 32-byte behavior. Registration failure after one successful thread is treated as fatal process incoherence.
- Study notes: this file explains the library’s compatibility model. Key idea: `rseq_size` is feature size, `rseq_alloc_size` is allocated/registered area, and `rseq_offset` is always TP-relative even when libc owns registration.
