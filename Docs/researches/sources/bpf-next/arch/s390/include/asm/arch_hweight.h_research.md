# Research: sources/bpf-next/arch/s390/include/asm/arch_hweight.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/arch_hweight.h`
Purpose/role: architecture-optimized population-count helpers used by generic bitops/hweight code. Key functions are `popcnt_z196()`, `popcnt_z15()`, and the `__arch_hweight{64,32,16,8}()` family.

Dependencies/integration: compile-time march feature macros choose instruction variants; fallback is the software hweight implementation. Risks/study notes: z196 uses a partial-popcount instruction and then folds the result manually, while z15 uses a mode that directly returns the full count.
