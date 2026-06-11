# Research: sources/bpf-next/arch/csky/include/asm/bitops.h

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/csky/include/asm/bitops.h`
- Purpose: csky bit-operation intrinsics plus generic bitops composition.
- Key symbols: `ffs`, `__ffs`, `fls`, `__fls` using `brev`/`ff1`, then inclusion of generic sched/hweight/lock/atomic/non-atomic bitops.
- Dependencies/integration: must be included via `<linux/bitops.h>`.
- Risks: low-level intrinsics must match compiler expectations for `__attribute_const__`.
- Study notes: local code only covers the instructions csky can do efficiently.
