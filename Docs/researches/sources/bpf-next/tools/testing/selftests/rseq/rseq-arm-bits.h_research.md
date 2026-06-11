# Research: sources/bpf-next/tools/testing/selftests/rseq/rseq-arm-bits.h

Source group: `group-004665-739b231ca7b7`
Grouped report: `Docs/researches/groups/group-004665-739b231ca7b7_research.md`

## `sources/bpf-next/tools/testing/selftests/rseq/rseq-arm-bits.h`
- Purpose: ARM32 implementation of the templated rseq primitive bodies for compare/store, add, two-compare store, try-store+store, and try-memcpy+store.
- Important symbols: template-generated functions `rseq_*` via `RSEQ_TEMPLATE_IDENTIFIER(...)`; uses `RSEQ_ASM_DEFINE_TABLE`, `RSEQ_ASM_STORE_RSEQ_CS`, `RSEQ_ASM_CMP_CPU_ID`, and optional `RSEQ_COMPARE_TWICE`.
- Dependencies/integration: meant to be included multiple times from `rseq-arm.h` under different template macros (`CPU_ID`, `MM_CID`, relaxed/release). Depends on `rseq-bits-template.h` naming and `rseq_get_abi()`.
- Risks: heavy `asm goto`; correctness depends on exact register/clobber setup and restore paths, especially in `trymemcpy` which saves scratch state manually. `copylen <= 4kB` is documented but not enforced here.
- Study notes: this file is the architecture-specific realization of the generic API in `rseq.h`; compare it with other backends to see the invariant rseq protocol versus ISA-specific instruction sequences.
