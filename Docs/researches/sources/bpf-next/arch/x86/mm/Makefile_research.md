# Research: sources/bpf-next/arch/x86/mm/Makefile

Source group: `group-000948-74ab33d3e9d1`
Grouped report: `Docs/researches/groups/group-000948-74ab33d3e9d1_research.md`

## `sources/bpf-next/arch/x86/mm/Makefile`
Purpose: build and instrumentation policy for `arch/x86/mm`. Important configuration: disables KCOV/KASAN/KCSAN/KMSAN for selected objects, removes `-pg` under function tracing for sensitive files, lists `obj-y` and config-gated objects like `pti.o`, `mem_encrypt*.o`, `hugetlbpage.o`, `debug_pagetables.o`. Dependencies/integration: this file encodes which MM features compile into x86 and which sanitizers are suppressed for correctness/bootability. Risks: many objects are explicitly exempted from tooling because instrumentation breaks low-level assumptions, so refactors that move code across objects can unintentionally change sanitizer/tracing coverage.
