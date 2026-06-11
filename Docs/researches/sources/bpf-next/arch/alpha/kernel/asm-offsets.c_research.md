# Research: sources/bpf-next/arch/alpha/kernel/asm-offsets.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/asm-offsets.c`
- Purpose: emits assembly-visible offsets/sizes for `thread_info`, `pt_regs`, `switch_stack`, and machine-vector HAE fields.
- Dependencies/integration/risk/study notes: ties C struct layout directly to assembly in `entry.S` and other low-level code through `DEFINE()`. Any struct change without regenerating and auditing these offsets would break stack handling or HAE restore paths.
