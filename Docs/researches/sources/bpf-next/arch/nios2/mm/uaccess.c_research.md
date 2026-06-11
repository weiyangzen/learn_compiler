# Research: sources/bpf-next/arch/nios2/mm/uaccess.c

Source group: `group-000799-3d49ea12aab2`
Grouped report: `Docs/researches/groups/group-000799-3d49ea12aab2_research.md`

## `sources/bpf-next/arch/nios2/mm/uaccess.c`
Purpose: assembly implementations of `raw_copy_from_user` and `raw_copy_to_user`. They optimize aligned byte/halfword/word copying with exception-table recovery and export both symbols. Integration role: performance-critical base used by inline uaccess macros; risk: correctness hinges on the handwritten state machine and extable entries.
