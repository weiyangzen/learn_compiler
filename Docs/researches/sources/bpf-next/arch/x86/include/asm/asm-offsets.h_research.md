# Research: sources/bpf-next/arch/x86/include/asm/asm-offsets.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/asm-offsets.h`
- Purpose: thin bridge to generated offset constants.
- Important symbols: only `#include <generated/asm-offsets.h>`.
- Dependencies/integration: consumed by assembly/C mixed low-level code that needs build-generated structure offsets.
- Risks/study notes: correctness depends entirely on the generated file; this header itself carries no policy.
