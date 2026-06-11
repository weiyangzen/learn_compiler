# Research: sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/processor.h

Source group: `group-004624-c88fdef67128`
Grouped report: `Docs/researches/groups/group-004624-c88fdef67128_research.md`

## `sources/bpf-next/tools/testing/selftests/kvm/include/loongarch/processor.h`
- Purpose: LoongArch processor definition header spanning asm register aliases, page-table bit layout, CSR numbers/bitfields, CPUCFG/CSR access macros, exception-register frame layout, vector table abstractions, vCPU/descriptor-table setup hooks, and IRQ masking helpers.
- Dependencies/integration: shared by both C and assembly paths via `#ifndef __ASSEMBLER__`; guest exception/timer/PMU code relies on its CSR and frame definitions, while host code uses the setup prototypes.
- Risks/study: ABI-sensitive constants like CSR numbers and `struct ex_regs` offsets must stay synchronized with any assembly handlers. The duplicated `PLV_MASK` definition is identical here, but it is easy maintenance debt.
